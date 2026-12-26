# GitFresh
A Developer Experience Tool to Keep Git local Repositories Updated 😎

## Use Cases

**Collaborative Software Development**: In software development teams, multiple members may work on a shared project. Keeping local repositories updated ensures that everyone is working with the latest version of the code and reduces integration conflicts.

**Frontend and Backend Integration**: In a local integration environment, a frontend developer needs to keep their local repository updated with the latest changes from the develop backend API, which is being developed by a teammate, to ensure smooth integration.

> Feel free to use the gitfresh tool for other scenarios as well!

## Install

Gitfresh is available for MacOS and Linux via Homebrew.

First, you should install [HomeBrew](https://brew.sh/).

Then, run the following command:

```bash
brew install apolo96/tap/gitfresh
```

Check installation:

```bash
gitfresh version
```

For Windows via [Scoop](https://scoop.sh/):

```bash
scoop bucket add gitfresh https://github.com/apolo96/scoop-bucket.git
```

```bash
scoop install gitfresh
```

## Quickstart

GitFresh is a tool powered by Github and Ngrok.

> I hope to add support to other git server providers in the future.

### Requirements

- Github Token
- Ngrok Token

You can go to Github to create a new token with `admin:repo_hook` scope: 

https://github.com/settings/tokens

You can go to Ngrok to get a personal token:

https://dashboard.ngrok.com/get-started/your-authtoken

### Initialize Workspace

After installing GitFresh via Homebrew and getting GitHub and Ngrok tokens, then you can initialize a workspace:

First, go to the **working directory that contains your Git repositories** and run the following command:

```bash
gitfresh config
```

It opens the CLI Form where you should enter the GitHub and Ngrok tokens.

The TunnelDomain input is OPTIONAL, by default Ngrok generates a random DNS.

If you prefer, you can create a custom domain at: 
https://dashboard.ngrok.com/cloud-edge/domains.


Finally, run the following command:

```bash
gitfresh init
```

This command can take some seconds for startup services. 

### Add new repository

You can add new repositories to Gitfresh. Running the following command:

```bash
gitfresh scan
```

### Discover the CLI

```bash
gitfresh -help
```


## How It Works

GitFresh creates GitHub webhooks to send notifications of events git-push through an internet tunnel provided by Ngrok that triggers repository updates on the local machine (gitfresh agent)

![gitfresh-architecture](https://i.ibb.co/m0RwD9Q/gitfresh.png)
 
## Developer Guide

Basic steps to start developing on GitFresh: setting up the environment, building the project, running locally, and testing.

### Requirements

- Go 1.22.x o superior

### Getting Started

Clone the repository to your local machine:

```bash
git clone https://github.com/apolo96/gitfresh.git && cd gitfresh
```

### Config Environment

Para ejecutar ciertas funcionalidades locales es conveniente exportar variables de entorno:

- `GITHUB_TOKEN` — token con permisos para administrar webhooks (solo para workflows que crean webhooks).
- `NGROK_TOKEN` — token de ngrok si vas a probar el túnel HTTP.

Ejemplo:

```bash
export GITHUB_TOKEN=<your_github_token>
export NGROK_TOKEN=<your_ngrok_token>
```

### Run Application Locally

Install dependencies:

```bash
go mod tidy
```

Start the API server (agent):

```bash
go run ./cmd/api
```

Run the CLI by demand or to initialize the configuration:

```bash
go run ./cmd/cli --help
go run ./cmd/cli config
```

### Run Tests

Run unit tests:

```bash
go test -v .
```

Run CLI integration tests:

> **Warning**: integration tests compile local binaries and delete `~/.gitfresh` during cleanup.

First, go to `./cmd/cli` and configure environment variables:

```bash
cd ./cmd/cli && cp .env.example .env
```

Then, edit the `.env` file to set `TEST_TUNNEL_TOKEN`, `TEST_GIT_SERVER_TOKEN`, `TEST_TUNNEL_DOMAIN`, and `TEST_GIT_WORKDIR`.

Finally, run the tests:

```bash
go test -tags=integration -v ./cmd/cli
```

### Build project

Create indivual binaries for the two main components: 

CLI

```bash
go build ./cmd/cli
```

API (agent)

```bash
go build ./cmd/api
```

Or build both like a release version with:

```bash
make build
```
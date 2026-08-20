If you wish to build from source or contribute follow the steps below.

## Prerequisites

Make sure you have installed the following packages:
* [Node](https://nodejs.org/en/download/) >=`24` (the repo pins an exact version in [.nvmrc](https://github.com/redis/RedisInsight/blob/main/.nvmrc), so `nvm use` picks the right one)
* [npm](https://www.npmjs.com/package/npm) >=`11.10.0` (ships with Node)

Some native dependencies (`better-sqlite3`, `keytar`) are built during install and need system libraries:

* **Linux**: `sudo apt-get install libsecret-1-dev rpm`
* **macOS**: `brew install libsecret`
* **Windows**: no extra packages, but the build toolchain that ships with Node is required

## Directory Structure

The cloned repository has the following directory structure:
- `redisinsight/ui` - Contains the frontend code (React + Vite)
- `redisinsight/api` - Contains the backend code (NestJS)
- `redisinsight/desktop` - Contains the Electron main process code
- `redisinsight/api-client` - Generated OpenAPI client consumed by the frontend (gitignored, see [Installation](#installation))
- `docs` - Contains the documentation
- `scripts` - Build scripts and other build-related files
- `configs` - Webpack configuration for the Electron main process, and other build-related files. The frontend is built with Vite, configured in `redisinsight/ui/vite.config.mjs`
- `packages` - Shared internal packages
- `tests` - Contains e2e tests

## Installation

Before development or building, install dependencies in all three workspaces:

```bash
npm install --prefix redisinsight        # Electron native deps, needed for the desktop app and packaging
npm install --prefix redisinsight/api    # backend, and generates redisinsight/api-client
npm install                              # root: frontend, desktop and tooling
```

> **_NOTE_**: The first command is only needed for the Electron flow (`npm run dev:desktop` and packaging). If you are working on the web app, running the UI and the API, the last two are enough.

### The generated API client

The frontend imports types and services from `apiClient`, which is an alias to `redisinsight/api-client`. That directory is **generated** from the backend's OpenAPI spec and is gitignored, so it does not exist in a fresh clone. It is created by the `postinstall` hook of the `redisinsight/api` workspace.

If the directory is missing, or you change the backend API and want to refresh it, run:

```bash
npm run generate:api-client
```

Generation boots the backend to dump its Swagger document, so it requires the `redisinsight/api` dependencies to have installed successfully. A failed generation only prints a warning during install, it does not abort it.

## Build

### Packaging the desktop app

#### Building statics for the enablement area and default plugins

Run `npm run build:statics` or `npm run build:statics:win` for Windows

After you have installed all dependencies you can package the app.

#### Production

```bash
npm run package:prod
```

The packaged installer will become available in the folder _./release_.

## Development

### Developing desktop app

#### Running the RedisInsight desktop app (runs all: API + UI + Electron)

```bash
npm run dev:desktop
```

### Developing using web

#### Running the RedisInsight backend part

Run `npm run dev:api` to start a local API at `localhost:5540`.

```bash
npm run dev:api
```

While the API is running, open your browser and navigate to http://localhost:5540/api/docs. You should see the Swagger UI.

#### Running frontend part of the app

Run `npm run dev:ui` to start a local server for UI.

```bash
npm run dev:ui
```

Web interface will be available at http://localhost:8080.

Now servers will watch for changes and automatically build for you.

## Before you open a pull request

Both of these run in CI and must pass:

```bash
npm run lint
npm run type-check
```

`type-check` compares against per-project error baselines. See [CONTRIBUTING.md](https://github.com/redis/RedisInsight/blob/main/CONTRIBUTING.md) for branch naming, commit conventions, and how to refresh a baseline.

## Running frontend tests

#### Run UI unit tests

```bash
npm test
```

## Running backend tests

### Run backend unit tests

#### Plain tests

```bash
npm run test --prefix redisinsight/api
```

#### Tests with coverage

```bash
npm run test:cov --prefix redisinsight/api
```

### Run backend integration tests (using local server)

#### Plain tests

```bash
npm run test:api --prefix redisinsight/api
```

#### Tests with coverage

```bash
npm run test:api:cov --prefix redisinsight/api
```

> **_NOTE_**: Using `test:api*` scripts you should have redis server up and running.
>
> By default tests will look on `localhost:6379` without any auth.
> To customize tests configs, you should run test with proper environment variables.

Example:

If you have redis server running on a different host or port `somehost:7777` with default user pass `somepass`

You should run test commands with such environment variables

#### Plain tests

```bash
TEST_REDIS_HOST=somehost \
TEST_REDIS_PORT=7777 \
TEST_REDIS_PASSWORD=somepass \
npm run test:api --prefix redisinsight/api
```

You can find all possible environment variable available in the [constants.ts](https://github.com/redis/RedisInsight/blob/main/redisinsight/api/test/helpers/constants.ts) file

### Run backend integration tests (using docker)

Please check [this documentation](https://github.com/redis/RedisInsight/blob/main/redisinsight/api/test/README.md) as well.

Here you should not care about tests and local redis database configuration

We will spin up server inside docker container and run tests over it

#### run this command

```bash
./redisinsight/api/test/test-runs/start-test-run.sh -r oss-st-6
```
- -r - is the Redis Test Environment name

Several test environments are supported so tests can run against various Redis databases, for example `oss-st-6` (OSS Standalone v6 with all modules), `oss-clu` (OSS Cluster), `oss-sent` (OSS Sentinel) or `re-st` (Redis Enterprise with Standalone inside). See [test-runs](https://github.com/redis/RedisInsight/tree/main/redisinsight/api/test/test-runs) for the full list of environment names.

## Running E2E tests

E2E tests use Playwright and live in [tests/e2e-playwright](https://github.com/redis/RedisInsight/tree/main/tests/e2e-playwright).

See its [README](https://github.com/redis/RedisInsight/blob/main/tests/e2e-playwright/README.md) for prerequisites, installation, configuration and how to run the Chromium and Electron suites.

## Troubleshooting

### `Failed to resolve import "apiClient"`

The generated API client is missing. See [The generated API client](#the-generated-api-client) above.

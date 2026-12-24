# Cordova Hot Code Push CLI (`cordova-hot-code-push-cli-renew-20`)

[![Node.js Version](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen.svg)](https://nodejs.org/)
[![Version](https://img.shields.io/badge/version-2.0.2-blue.svg)](./package.json)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./package.json)

A modernized, **Node.js 18+ and 20+ compatible** command-line utility for the [Cordova Hot Code Push Plugin](https://github.com/nordnet/cordova-hot-code-push). It helps you build, locally preview, and deploy web asset updates (`www/`) to your Cordova mobile apps over the air—without needing to resubmit to the Apple App Store or Google Play Store.

> This package (`cordova-hot-code-push-cli-renew-20`) is a modernized fork of the original deprecated [`nordnet/cordova-hot-code-push-cli`](https://github.com/nordnet/cordova-hot-code-push-cli), updated for modern Node.js runtimes and dependencies.

---

## Key Features

- **Node.js 18+ & 20+ Compatible**: Fully modernized dependencies and Babel 7 build pipeline.
- **Manifest & Config Generation**: Automatically generates `chcp.json` and MD5-hashed `chcp.manifest` files from your web assets.
- **Live Local Development Server**: Watches your web directory with `chokidar`, rebuilds on save, serves assets locally (with optional `ngrok` public tunneling), and pushes instant reload events to connected devices via Socket.IO.
- **One-Command AWS S3 Deployment**: Builds and uploads your web bundle directly to Amazon S3 (with optional bucket prefixing and cache-busting headers).
- **Custom Hosting Support**: Works with any static HTTP/HTTPS server or CDN—just generate the build files with `cordova-hcp build` and upload them yourself.
- **CI/CD Friendly**: Supports CLI flag overrides for non-interactive prompts and environment variables for custom release versions and server configuration.

---

## Table of Contents

- [What's New in v2.x](#whats-new-in-v2x)
- [Requirements & Compatibility](#requirements--compatibility)
- [Installation](#installation)
  - [Migration from v1.x](#migration-from-v1x)
- [Quick Start](#quick-start)
  - [Production Release Workflow](#production-release-workflow)
  - [Local Development Workflow](#local-development-workflow)
- [Commands Reference](#commands-reference)
  - [`cordova-hcp init`](#cordova-hcp-init)
  - [`cordova-hcp build`](#cordova-hcp-build)
  - [`cordova-hcp server`](#cordova-hcp-server)
  - [`cordova-hcp login`](#cordova-hcp-login)
  - [`cordova-hcp deploy`](#cordova-hcp-deploy)
- [Configuration & Generated Files](#configuration--generated-files)
  - [`cordova-hcp.json`](#cordova-hcpjson)
  - [`.chcpignore` & Default Ignore List](#chcpignore--default-ignore-list)
  - [Recommended `.gitignore` Entries](#recommended-gitignore-entries)
- [Environment Variables](#environment-variables)
- [AWS S3 Setup & Notes](#aws-s3-setup--notes)
- [Troubleshooting](#troubleshooting)
- [Development & Contributing](#development--contributing)
- [Credits & License](#credits--license)

---

## What's New in v2.x

### v2.0.2
- Refactored the AWS S3 deployment pipeline for more reliable parallel uploads and clearer per-file progress and error reporting.

### v2.0.0
- **Node.js 18+ & 20+ Support**: Updated runtime compatibility and dependencies for modern Node.js environments.
- **Modernized Dependencies**: Upgraded `express`, `socket.io` (v4), `yargs` (v17), `fs-extra` (v11), `minimatch` (v9), `ngrok` (v4), `lodash`, and `async`.
- **Reliable File Watching**: Replaced the legacy `watch` package with `chokidar`.
- **AWS SDK Integration**: Updated S3 deployment to use `aws-sdk` v2 directly.
- **Modern Build Tooling**: Migrated transpilation to Babel 7 with source maps, ESLint 8, and Mocha 10.

---

## Requirements & Compatibility

- **Node.js**: `>= 18.0.0` (tested on Node.js 18 and 20+)
- **npm**: v8 or newer recommended
- **Cordova Project**: Installed with the Cordova Hot Code Push plugin

| Package | Version | Node.js Support | Status |
|---------|---------|-----------------|--------|
| `cordova-hot-code-push-cli-renew-20` | **v2.0.0+** | **18.0.0+** (including 20+) | Active |
| `cordova-hot-code-push-cli` (original) | v1.1.1 | 0.10.3 – 5.1.0 | Legacy / Deprecated |

---

## Installation

Install globally via npm:

```sh
npm install -g cordova-hot-code-push-cli-renew-20
```

Or install locally as a dev dependency in your Cordova project and run via `npx`:

```sh
npm install --save-dev cordova-hot-code-push-cli-renew-20
npx cordova-hcp <command>
```

### Migration from v1.x

If you are upgrading from the original `cordova-hot-code-push-cli`:

1. Uninstall the legacy package:
   ```sh
   npm uninstall -g cordova-hot-code-push-cli
   ```
2. Install the Node.js 20+ compatible package:
   ```sh
   npm install -g cordova-hot-code-push-cli-renew-20
   ```
3. Verify your Node.js version is 18 or higher:
   ```sh
   node --version
   ```

Your existing `cordova-hcp.json`, `.chcpignore`, `.chcplogin`, and CLI commands remain fully compatible.

---

## Quick Start

All `cordova-hcp` commands must be executed from the **root directory** of your Cordova project:

```text
MyCordovaApp/
├── config.xml
├── cordova-hcp.json   # Created by `cordova-hcp init`
├── .chcpignore        # Optional: custom ignore rules
├── .chcplogin         # Created by `cordova-hcp login` (keep out of Git!)
├── platforms/
├── plugins/
└── www/
    ├── index.html
    ├── chcp.json      # Generated by `cordova-hcp build`
    └── chcp.manifest  # Generated by `cordova-hcp build`
```

### Production Release Workflow

```sh
# 1. Initialize project configuration (once)
cordova-hcp init

# 2. Save AWS S3 credentials (once, if deploying to S3)
cordova-hcp login

# 3. Build manifest and release config
cordova-hcp build

# 4. Build and deploy to Amazon S3
cordova-hcp deploy
```

> Note: `cordova-hcp deploy` automatically runs `build` before uploading, so for subsequent releases you can simply run `cordova-hcp deploy` (or `cordova-hcp build` if uploading to your own server).

### Local Development Workflow

```sh
# 1. Start the local live-reload server from your project root
cordova-hcp server

# 2. In another terminal, run your app on an emulator or device
cordova run
```

Any change saved inside `www/` triggers an automatic rebuild and pushes a reload event to connected devices.

---

## Commands Reference

General usage:

```sh
cordova-hcp <command> [www_directory] [options]
```

| Command | Description |
|---------|-------------|
| `init` | Interactively creates `cordova-hcp.json` in the project root. |
| `build` | Generates `chcp.json` and `chcp.manifest` inside the web directory. |
| `server` | Starts a local Express + Socket.IO dev server (with optional `ngrok` tunnel) and watches for file changes. |
| `login` | Prompts for AWS Access Key ID & Secret Access Key and stores them in `.chcplogin`. |
| `deploy` | Runs `build` and uploads the web directory to Amazon S3. |

---

### `cordova-hcp init`

Initializes your project by creating `cordova-hcp.json` in the project root.

```sh
cordova-hcp init
```

#### Interactive Prompts

| Prompt / Field | Required | Default | Description & Validation |
|----------------|----------|---------|--------------------------|
| `name` | Yes | — | Project name (letters, numbers, spaces, dashes). |
| `s3bucket` | For S3 deploy | — | Amazon S3 bucket name (letters, numbers, dots, dashes). Leave blank if using your own hosting server. |
| `s3prefix` | No | — | Optional subdirectory path inside the S3 bucket (e.g., `releases/prod/`). **Must end with a trailing `/`.** |
| `s3region` | For S3 deploy | `us-east-1` | AWS region. Prompt validates: `us-east-1`, `us-west-2`, `us-west-1`, `eu-west-1`, `eu-central-1`, `ap-southeast-1`, `ap-southeast-2`, `ap-northeast-1`, `sa-east-1`. |
| `ios_identifier` | No | — | App Store ID (e.g., `id123456789`) used to redirect users when a native update is required. |
| `android_identifier` | No | — | Google Play package name (e.g., `com.example.myapp`). |
| `update` | Yes | `resume` | When to install downloaded updates: `start` (on app launch), `resume` (on launch or foreground resume), or `now` (immediately after download). |
| `content_url` | If no S3 bucket | Auto-generated for S3 | Full URL to the directory hosting your built web files. Prompted automatically if `s3bucket` is left blank. |

#### Example Session (Amazon S3)

```text
Running init
Please provide: Enter project name (required):  TestProject
Please provide: Amazon S3 Bucket name (required for cordova-hcp deploy):  chcp-test
Please provide: Path in S3 bucket (optional for cordova-hcp deploy):  app/prod/
Please provide: Amazon S3 region (required for cordova-hcp deploy):  (us-east-1) eu-west-1
Please provide: IOS app identifier:  id123456789
Please provide: Android app identifier:  com.example.chcp.testproject
Please provide: Update method (required):  (resume) start
Project initialized and cordova-hcp.json file created.
If you wish to exclude files from being published, specify them in .chcpignore
Before you can push updates you need to run "cordova-hcp login" in project directory
```

Generated `cordova-hcp.json`:

```json
{
  "name": "TestProject",
  "s3bucket": "chcp-test",
  "s3prefix": "app/prod/",
  "s3region": "eu-west-1",
  "ios_identifier": "id123456789",
  "android_identifier": "com.example.chcp.testproject",
  "update": "start",
  "content_url": "https://s3-eu-west-1.amazonaws.com/chcp-test/app/prod/"
}
```

> **Note on `content_url` generation**: For `us-east-1`, the generated URL uses `https://s3.amazonaws.com/<s3bucket>/<s3prefix>`. For all other regions, it uses `https://s3-<s3region>.amazonaws.com/<s3bucket>/<s3prefix>`.

#### Non-Interactive / CI Usage

Because `init` passes CLI arguments to `prompt.override`, you can supply answers as flags:

```sh
cordova-hcp init \
  --name="TestProject" \
  --s3bucket="chcp-test" \
  --s3prefix="app/prod/" \
  --s3region="eu-west-1" \
  --ios_identifier="id123456789" \
  --android_identifier="com.example.chcp.testproject" \
  --update="start"
```

---

### `cordova-hcp build`

Generates `chcp.json` and `chcp.manifest` inside your web assets directory so the app can check for and apply updates.

```sh
cordova-hcp build [www_directory] [options]
```

#### Arguments & Options

- `[www_directory]` — Relative path to your web assets directory (defaults to `www`).
- `--content_url <url>` — Overrides `content_url` in the generated `chcp.json` without modifying `cordova-hcp.json`.
- `--localdev` — Forces `"update": "now"` in the generated `chcp.json`.
- `VERSION` env var — Sets a custom `release` identifier instead of the default timestamp (`YYYY.MM.DD-HH.MM.SS`).

#### Examples

```sh
# Build default ./www directory
cordova-hcp build

# Build a custom web output directory (e.g., dist or build)
cordova-hcp build dist

# Build with a custom release version and content URL override
VERSION=2.4.0 cordova-hcp build --content_url="https://cdn.example.com/app/"
```

#### Output

```text
Running build
Config { ... }
Build 2025.08.26-14.30.12 created in /path/to/TestProject/www
```

Generated files inside `www/`:

1. **`www/chcp.json`** — Copies properties from `cordova-hcp.json` and injects `release`. If `cordova-hcp.json` does not exist, a minimal config with `"autogenerated": true` is created.
2. **`www/chcp.manifest`** — Alphabetically sorted JSON array of every non-ignored, non-hidden file and its MD5 hash:
   ```json
   [
     {
       "file": "css/app.css",
       "hash": "d41d8cd98f00b204e9800998ecf8427e"
     },
     {
       "file": "index.html",
       "hash": "9e107d9d372bb6826bd81d3542a419d6"
     }
   ]
   ```

---

### `cordova-hcp server`

Starts a local development server that watches your web directory for changes, automatically rebuilds `chcp.json` and `chcp.manifest`, and notifies connected devices over Socket.IO to hot-reload.

```sh
cordova-hcp server [www_directory]
```

#### How It Works

1. Opens a public HTTPS tunnel via `ngrok` (unless `DISABLE_PUBLIC_TUNNEL` is set) and writes `.chcpenv` in the project root with `content_url` and `config_url`.
2. Starts an Express static server with gzip compression enabled and HTTP caching/ETags disabled on `http://localhost:31284` (configurable via `PORT`).
3. Attaches a Socket.IO server to broadcast `release` events to connected mobile apps.
4. Runs an initial `build` with `update: "now"`.
5. Watches `[www_directory]` using `chokidar` (debounced at 500ms), ignoring hidden files and patterns from `.chcpignore`. Whenever a file is added or modified, it rebuilds and emits a `release` event.

#### Example Output

```text
Running server
Checking:  /path/to/TestProject/www
local_url http://localhost:31284
Build 2025.08.26-14.35.10 created in /path/to/TestProject/www
cordova-hcp local server available at: http://localhost:31284
cordova-hcp public server available at: https://19d5cfa2.ngrok.io
a user connected
File changed:  /path/to/TestProject/www/index.html
Build 2025.08.26-14.36.02 created in /path/to/TestProject/www
Should trigger reload for build: 2025.08.26-14.36.02
```

#### Customizing the Dev Server

```sh
# Use a custom local port
PORT=8080 cordova-hcp server

# Disable ngrok public tunneling (e.g., LAN-only development or offline use)
DISABLE_PUBLIC_TUNNEL=true cordova-hcp server

# Combine with a custom LAN URL and custom web directory
DISABLE_PUBLIC_TUNNEL=true cordova-hcp server dist --content_url="http://192.168.1.50:31284"
```

> **Note**: Hot code push only updates web assets (`www/`). If you install, remove, or update a native Cordova plugin, you must rebuild and reinstall the native app via `cordova run`.

---

### `cordova-hcp login`

Prompts for your Amazon S3 credentials and saves them to `.chcplogin` in the project root. Requires `cordova-hcp.json` to exist first (run `cordova-hcp init` before `login`).

```sh
cordova-hcp login
```

#### Example Session

```text
Running login
Please provide: Amazon Access Key Id:  AKIAIOSFODNN7EXAMPLE
Please provide: Amazon Secret Access Key:  wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
```

Generated `.chcplogin`:

```json
{
  "key": "AKIAIOSFODNN7EXAMPLE",
  "secret": "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"
}
```

#### Non-Interactive / CI Usage

```sh
cordova-hcp login --key="$AWS_ACCESS_KEY_ID" --secret="$AWS_SECRET_ACCESS_KEY"
```

> **Security Warning**: Never commit `.chcplogin` to version control! Add it to your `.gitignore`:
> ```sh
> echo '.chcplogin' >> .gitignore
> ```

---

### `cordova-hcp deploy`

Builds the project (`cordova-hcp build`) and uploads all non-ignored files (including `chcp.json` and `chcp.manifest`) to the configured Amazon S3 bucket. Requires both `cordova-hcp.json` and `.chcplogin`.

```sh
cordova-hcp deploy [www_directory]
```

#### Example Output

```text
Running deploy
Config {
  name: 'TestProject',
  s3bucket: 'chcp-test',
  s3region: 'eu-west-1',
  ios_identifier: 'id123456789',
  android_identifier: 'com.example.chcp.testproject',
  update: 'start',
  content_url: 'https://s3-eu-west-1.amazonaws.com/chcp-test',
  release: '2025.08.26-15.02.28'
}
Build 2025.08.26-15.02.28 created in /path/to/TestProject/www
Starting deploy process...
Config loaded successfully
Credentials loaded successfully
Deploy started
Updated /path/to/TestProject/www/chcp.json -> https://chcp-test.s3.eu-west-1.amazonaws.com/chcp.json
Updated /path/to/TestProject/www/chcp.manifest -> https://chcp-test.s3.eu-west-1.amazonaws.com/chcp.manifest
Updated /path/to/TestProject/www/index.html -> https://chcp-test.s3.eu-west-1.amazonaws.com/index.html
Deploy done
```

#### Upload Behavior

- Files are uploaded with `ACL: 'public-read'`.
- Files are uploaded with `CacheControl: 'no-cache, no-store, must-revalidate'` and `Expires: 0` so devices always fetch fresh releases.
- If `s3prefix` is set in `cordova-hcp.json`, all uploaded keys are prefixed with it (e.g., `<s3prefix>/index.html`).
- Supports `VERSION` environment variable and `--content_url` flag (forwarded to the internal `build` step).

---

## Configuration & Generated Files

| File | Location | Purpose | Commit to Git? |
|------|----------|---------|----------------|
| `cordova-hcp.json` | Project root | Base configuration used by `build` and `deploy`. | Yes |
| `.chcpignore` | Project root | Additional glob patterns to exclude from builds, deploys, and file watching. | Yes |
| `.chcplogin` | Project root | AWS S3 Access Key ID and Secret Access Key. | **No** |
| `.chcpenv` | Project root | Local dev server URLs (`content_url`, `config_url`) written by `server`. | **No** |
| `chcp.json` | `www/` | Generated release configuration read by the mobile plugin. | Optional |
| `chcp.manifest` | `www/` | Generated list of relative file paths and MD5 hashes. | Optional |

### `cordova-hcp.json`

You can create or edit `cordova-hcp.json` manually to include any property supported by the [Cordova Hot Code Push plugin](https://github.com/nordnet/cordova-hot-code-push) (such as `min_native_interface`, `autogenerated`, custom `content_url`, etc.):

```json
{
  "name": "MyApp",
  "ios_identifier": "id123456789",
  "android_identifier": "com.example.myapp",
  "update": "resume",
  "min_native_interface": 1,
  "content_url": "https://cdn.example.com/mobile_content/"
}
```

### `.chcpignore` & Default Ignore List

By default, all hidden files (dotfiles) and the following paths are automatically ignored:

```text
.DS_Store
node_modules/*
node_modules\*
chcp.json
chcp.manifest
.chcp*
.gitignore
.gitkeep
.git
package.json
```

> Note: `chcp.json` and `chcp.manifest` are excluded from the manifest hash calculation during `build`, but are automatically included when uploading during `deploy`.

To exclude additional files or directories, create a `.chcpignore` file in your project root. User patterns are merged with the default ignore list, and lines starting with `#` are treated as comments:

```gitignore
# Exclude source maps and temporary files
*.map
tmp/*

# Exclude unused assets
images/raw/*
docs/*
```

### Recommended `.gitignore` Entries

```gitignore
.chcplogin
.chcpenv
```

---

## Environment Variables

| Variable | Applies To | Default | Description |
|----------|------------|---------|-------------|
| `VERSION` | `build`, `deploy` | `YYYY.MM.DD-HH.MM.SS` | Overrides the generated `release` string in `chcp.json`. |
| `PORT` | `server` | `31284` | Port for the local Express & Socket.IO development server. |
| `DISABLE_PUBLIC_TUNNEL` | `server` | `false` | Set to any truthy value (e.g., `true` or `1`) to skip creating an `ngrok` tunnel. |

---

## AWS S3 Setup & Notes

When using `cordova-hcp deploy`:

1. **IAM Permissions**: The IAM user whose credentials are in `.chcplogin` needs `s3:PutObject` and `s3:PutObjectAcl` permissions on `arn:aws:s3:::<your-bucket>/*`.
2. **S3 Bucket ACLs / Object Ownership**: Because `deploy` uploads objects with `ACL: 'public-read'`, newer AWS S3 buckets (which default to *Bucket owner enforced / ACLs disabled*) may return an `AccessControlListNotSupported` error. To allow `cordova-hcp deploy` to upload directly:
   - In your S3 bucket's **Permissions → Object Ownership**, select **ACLs enabled** (*Bucket owner preferred* or *Object writer*).
   - Under **Block public access**, ensure public ACLs are not blocked if you serve assets directly from S3.
3. **Other AWS Regions**: If you use a newer AWS region not matched by the `cordova-hcp init` prompt validation (such as `ap-south-1`, `eu-west-2`, `us-east-2`, etc.), complete `init` with any region and then update `s3region` and `content_url` directly in `cordova-hcp.json`.

---

## Troubleshooting

- **`Cannot parse cordova-hcp.json. Did you run cordova-hcp init?`**
  Ensure you are running commands from the root directory of your Cordova project and that `cordova-hcp.json` exists and contains valid JSON.
- **`AccessControlListNotSupported` during `cordova-hcp deploy`**
  Your S3 bucket has ACLs disabled. See [AWS S3 Setup & Notes](#aws-s3-setup--notes) above.
- **`ngrok` fails to start during `cordova-hcp server`**
  If you are offline, behind a firewall, or don't have an ngrok auth token configured, run with `DISABLE_PUBLIC_TUNNEL=true cordova-hcp server` and point your app to your machine's local IP address.
- **Changes to Cordova plugins are not reflected via hot push**
  Hot code push only updates web files in `www/`. Reinstall the native build using `cordova run` whenever native plugins or `config.xml` change.

---

## Development & Contributing

Clone the repository and install dependencies:

```sh
git clone https://github.com/arthathagary-simato/cordova-hot-code-push-cli.git
cd cordova-hot-code-push-cli
npm install
```

### Available npm Scripts

| Script | Command | Description |
|--------|---------|-------------|
| Build | `npm run transpile` | Cleans `dist/` and compiles `src/` using Babel 7 with source maps. |
| Watch | `npm run dev` | Watches `src/` and transpiles continuously on file changes. |
| Lint | `npm run eslint` | Lints `src/` using ESLint (`eslint-config-airbnb-base`). |
| Test | `npm test` | Transpiles `src/` and runs the Mocha + Chai + Sinon test suite. |

### Project Structure

```text
cordova-hot-code-push-cli/
├── bin/
│   └── cordova-hcp       # CLI entry point
├── src/                  # ES6 source files (transpiled to dist/)
│   ├── build.js          # Manifest & chcp.json generation
│   ├── context.js        # CLI context, paths, and ignore list resolution
│   ├── deploy.js         # AWS S3 upload logic
│   ├── init.js           # Interactive cordova-hcp.json setup
│   ├── login.js          # Interactive .chcplogin setup
│   ├── server.js         # Express + Socket.IO + chokidar + ngrok dev server
│   └── utils.js          # Prompt and file writing helpers
├── dist/                 # Compiled output (generated via `npm run transpile`)
└── test/                 # Unit tests
```

---

## Credits & License

Based on the original [cordova-hot-code-push-cli](https://github.com/nordnet/cordova-hot-code-push-cli) created by Andreas Hassellöf for Nordnet Bank AB. Modernized and maintained for Node.js 18+ and 20+ compatibility.

Licensed under the **MIT License**.

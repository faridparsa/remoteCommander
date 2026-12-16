# RemoteCommander

RemoteCommander is a native macOS app that lets ChatGPT in a web browser run shell commands on your Mac with interactive approval prompts. Built in Swift 6 and SwiftUI for macOS 14.0+ on Apple Silicon, it runs a local HTTP and MCP server using Apple's `Network` framework and exposes it over a Cloudflare Quick Tunnel.

## Security model

- Interactive approval gate: incoming commands pause in a pending queue until you click Approve & Run or Reject. Optional auto-approval applies only to read-only commands when enabled in Settings.
- Risk classification: commands are checked against read-only prefixes (`ls`, `pwd`, `git status`, `cat`, `sw_vers`) and high-risk patterns (`rm -rf`, `sudo`, `dd`, `chmod -R 777`, `kill -9`, piped shell scripts) before execution.
- Bearer token authentication: `/api/execute` and `/mcp` reject requests without an `Authorization: Bearer <token>` header matching the locally generated token.
- Unprivileged execution: commands run under your standard macOS user account inside the configured working directory with a configurable timeout (60 seconds by default).
- Audit history: every approved, failed, timed-out, and rejected command is stored in the history view with timestamps, duration, exit code, `stdout`, and `stderr`.

## Features

- Native macOS window: includes views for command approvals, live terminal output, execution history, ChatGPT setup, and settings.
- Cloudflare Quick Tunnel: starts `cloudflared` from the app bundle to create a temporary `trycloudflare.com` HTTPS endpoint without an account or port forwarding.
- Dual ChatGPT integration: provides an OpenAPI 3.1 endpoint (`/api/execute`) for Custom GPT Actions and JSON-RPC 2.0 endpoints (`/mcp`, `/sse`) for MCP connectors.

## Endpoints

| Endpoint | Method | Auth | Purpose |
| :--- | :--- | :--- | :--- |
| `/health` | `GET` | None | Returns server status and version JSON. |
| `/openapi.json` | `GET` | None | Returns the OpenAPI 3.1 schema for Custom GPT Actions. |
| `/api/execute` | `POST` | Bearer | Queues a shell command and returns `stdout`, `stderr`, `exitCode`, and `durationMs`. |
| `/mcp` | `POST` | Bearer | Handles MCP JSON-RPC requests (`initialize`, `tools/list`, `tools/call` for `execute_command`). |
| `/sse` | `GET` | None | Advertises the `/mcp` endpoint for SSE clients. |

## Screenshots

- [Command approvals queue and risk classification](docs/screenshots/01-approvals.png)
- [Live terminal console output](docs/screenshots/02-terminal.png)
- [Execution history and output inspector](docs/screenshots/03-history.png)
- [ChatGPT setup and Cloudflare tunnel controls](docs/screenshots/04-chatgpt-setup.png)
- [Execution directory, shell, and security settings](docs/screenshots/05-settings.png)

## Download and installation

Download `RemoteCommander.zip` from [GitHub Releases](https://github.com/faridparsa/remoteCommander/releases/latest), unzip it, and move `RemoteCommander.app` into `/Applications`.

Because the app is not notarized for the Mac App Store, macOS Gatekeeper may show an unidentified developer warning on first launch. To open it, right-click (or Control-click) `RemoteCommander.app`, select Open, and confirm in the dialog. You can also clear the quarantine flag in Terminal:

```bash
xattr -cr /Applications/RemoteCommander.app
```

## Build from source

RemoteCommander requires macOS 14.0+ and the Swift 6 toolchain or Xcode Command Line Tools.

```bash
git clone https://github.com/faridparsa/remoteCommander.git
cd remoteCommander
bash scripts/build.sh
open RemoteCommander.app
```

The build script compiles the release binary, downloads the `cloudflared` ARM64 binary if missing, and assembles `RemoteCommander.app`.

## ChatGPT setup

1. Open `RemoteCommander.app` and go to ChatGPT Setup.
2. Start the Cloudflare tunnel, then copy the public HTTPS URL and Bearer token.
3. In ChatGPT (`chatgpt.com`), create a Custom GPT action with API Key authentication (`Bearer`) and paste the OpenAPI 3.1 schema from the setup tab.

## License

MIT License. See [LICENSE](LICENSE).

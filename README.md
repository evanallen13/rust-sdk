# copilot-sdk

A small async Rust SDK for talking to the GitHub Copilot CLI. It starts the CLI as a long-running subprocess, exchanges newline-delimited JSON with it over stdin/stdout, and keeps per-session conversation history for you.

> **Status:** early and experimental (`0.1.0`). The API is small and may change. It is not published to crates.io.

## Requirements

- Rust 1.85+ (Edition 2024)
- Linux or macOS (the CLI lookup uses Unix file permissions)
- A `copilot` executable on your `PATH`, or `COPILOT_CLI_PATH` set to its full path
- A GitHub account with Copilot access, authenticated with `gh auth login`

## Quick start

### In the devcontainer

The repo ships a devcontainer with Rust 1.85, Node.js 20, the GitHub CLI, and a `copilot` wrapper that forwards to `gh copilot`.

1. Open the repo in a devcontainer (VS Code or Codespaces).
2. Authenticate: `gh auth login`
3. Run the example:

```bash
cargo run --example quick_start
```

If `gh` was not authenticated when the container was created, the `gh-copilot` extension install is skipped. Install it after logging in:

```bash
gh extension install github/gh-copilot
```

### In your own project

Add the crate as a git dependency, along with Tokio:

```toml
[dependencies]
copilot-sdk = { git = "https://github.com/evanallen13/rust-sdk" }
tokio = { version = "1", features = ["rt-multi-thread", "macros"] }
```

```rust
use copilot_sdk::{Client, SessionConfig};

#[tokio::main]
async fn main() -> copilot_sdk::Result<()> {
    let client = Client::builder().build()?;
    client.start().await?;

    let session = client.create_session(SessionConfig::default()).await?;
    let response = session.send_and_collect("Hello!", None).await?;
    println!("{}", response);

    client.stop().await;
    Ok(())
}
```

## Usage

### Finding the CLI

`Client::builder().build()` resolves the executable in this order and returns `Error::CliNotFound` if none match:

1. The path passed to `ClientBuilder::cli_path`
2. The `COPILOT_CLI_PATH` environment variable
3. An executable named `copilot` on `PATH`

```rust
let client = Client::builder()
    .cli_path("/usr/local/bin/copilot")
    .build()?;
```

`build()` only resolves the path. Call `client.start()` to spawn the process before creating sessions, and `client.stop()` to shut it down.

### Sessions

A `Session` holds one conversation. Every call to `send_and_collect` sends the full history, then appends the reply, so follow-up messages keep their context. Create more than one session on the same client to keep conversations separate.

```rust
use copilot_sdk::{SendOptions, SessionConfig};

let session = client
    .create_session(SessionConfig {
        label: "code-review".into(),
        max_tokens: Some(1024),
        system_prompt: Some("You are a concise Rust reviewer.".into()),
    })
    .await?;

let first = session.send_and_collect("What does `Arc<Mutex<T>>` buy me?", None).await?;

let follow_up = session
    .send_and_collect(
        "Show a short example.",
        Some(SendOptions {
            context: Some("Target Tokio, not std threads.".into()),
        }),
    )
    .await?;
```

| `SessionConfig` field | Type | Default | Purpose |
| --- | --- | --- | --- |
| `label` | `String` | `"default"` | Name for the session, sent with each request |
| `max_tokens` | `Option<u32>` | `None` | Cap on tokens generated per response |
| `system_prompt` | `Option<String>` | `None` | Added once as the first message of the conversation |

`SendOptions::context` adds extra instructions to a single message only.

### Errors

Everything returns `copilot_sdk::Result<T>`, an alias for `Result<T, copilot_sdk::Error>`.

| Variant | Meaning |
| --- | --- |
| `CliNotFound` | No `copilot` executable could be located |
| `SpawnFailed` | The CLI process could not be started |
| `NotStarted` | `create_session` was called before `client.start()` |
| `ProcessExited` | The CLI closed its output or exited mid-conversation |
| `Io` | Reading from or writing to the process failed |
| `Serialization` | A request or response was not valid JSON |
| `CliError` | The CLI answered with an error message |
| `Timeout` | Reserved; no operation times out yet |

### Logging

The SDK emits [`tracing`](https://docs.rs/tracing) events: `info` when the CLI starts and stops, and `debug` for each request and response line. Install a subscriber such as `tracing-subscriber` in your application to see them. The CLI's own stderr is passed through to your terminal.

## How it works

`client.start()` runs `copilot --sdk-mode` with piped stdin and stdout. Each `send_and_collect` writes one JSON line and reads one JSON line back.

Request:

```json
{"session_label":"default","messages":[{"role":"user","content":"Hello!"}],"max_tokens":1024,"context":"..."}
```

`max_tokens` and `context` are omitted when unset. Message roles are `system`, `user`, and `assistant`.

Response:

```json
{"content":"Hi there!","error":null}
```

A non-null `error` becomes `Error::CliError`. `client.stop()` closes stdin so the process sees EOF and exits on its own.

The executable you point the SDK at must support this protocol. Any program that accepts `--sdk-mode` and speaks these two JSON shapes will work, which is handy for testing with a stub.

## Limitations

- Responses are returned whole; there is no streaming.
- Requests on one client are handled one at a time over a single process.
- There are no timeouts, so a CLI that never answers will hang the call.
- Windows is not supported.

## Project layout

```
src/
  lib.rs       Public exports and the crate Result type
  client.rs    Client, ClientBuilder, CLI path resolution
  session.rs   Session, SessionConfig, SendOptions, wire types
  process.rs   Subprocess wrapper and JSON-lines I/O
  error.rs     Error enum
examples/
  quick_start.rs
.devcontainer/ Rust 1.85 + Node.js 20 + GitHub CLI setup
```

## Development

```bash
cargo build
cargo clippy --all-targets
cargo fmt
cargo doc --open
```

## License

MIT, as declared in `Cargo.toml`.

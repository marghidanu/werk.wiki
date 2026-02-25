# Internals

## Execution

Every time you run a target job in Werk, the internal scheduler recursively inspects the job dependencies and builds a [directed acyclic graph](https://en.wikipedia.org/wiki/Directed_graph). From this graph, a [topological sort](https://en.wikipedia.org/wiki/Topological_sorting) determines the order in which jobs execute.

Werk's topological sort implementation produces a parallel execution plan by grouping independent jobs into stages. Jobs within the same stage run concurrently; stages execute sequentially.

```mermaid
graph BT
    test --> qa
    lint --> qa
    qa --> build
    build --> main
```

The scheduler resolves this into stages:

```
werk plan main
```

```
Stage 0: test, lint    (parallel)
Stage 1: qa
Stage 2: build
Stage 3: main
```

## Pipeline

```mermaid
flowchart TD
    A[Load config & dotenv files] --> B[Build execution plan]
    B --> C{For each stage}
    C --> D[Spawn executors in parallel]
    D --> E[Stream prefixed output]
    E --> F[Collect results]
    F --> G{Job failed?}
    G -- "Yes & can_fail: false" --> H[Stop pipeline]
    G -- "No or can_fail: true" --> C
    C -- "All stages done" --> I[Return PipelineResult]
    H --> I
```

The pipeline is responsible for orchestrating job execution:

1. Load the configuration and global dotenv files
2. Build the execution plan via the scheduler
3. For each stage:
   - Spawn executors for each job in the stage (up to `max_jobs` in parallel)
   - Stream output through color-coded prefixed writers
   - Collect results via channels
4. Stop early if a non-`can_fail` job fails or a termination signal is received
5. Return a `PipelineResult` containing all job outcomes

Each pipeline run gets a unique session UUID, available to jobs as `WERK_SESSION_ID`.

## Executors

An executor receives a job definition and context, then executes the commands while capturing output and recording the exit code.

### Local executor

Spawns a child process using the configured interpreter (default: `/bin/sh`) with `-c` and the concatenated commands. The working directory and environment variables are passed through. Handles `SIGTERM` for graceful shutdown.

### Docker executor

```mermaid
flowchart TD
    A[Check image exists] -- No --> B[Pull image]
    A -- Yes --> C[Create container]
    B --> C
    C --> D[Start container]
    D --> E[Stream logs]
    E --> F[Wait for exit]
    F --> G[Remove container]
```

1. Checks if the required image exists locally; pulls it if not (with per-image mutex to avoid duplicate pulls)
2. Creates a container with:
   - The working directory mounted at `/opt/workspace`
   - All context variables as environment
   - Configured volumes, entrypoint, and network mode
   - Labels for identification (`werk.job`, `werk.session`)
3. Starts the container and streams logs in real-time
4. Waits for completion and captures the exit code
5. Force-removes the container on cleanup or termination

## Vault

The vault provides field-level encryption for dotenv files using:

- **AES-256-CBC** for encryption
- **HMAC-SHA256** for authentication (Encrypt-then-MAC)
- **PBKDF2** with 600,000 iterations for key derivation

```mermaid
flowchart LR
    A[Password] --> B[PBKDF2]
    B --> C[Cipher Key + HMAC Key]
    C --> D[AES-256-CBC Encrypt]
    D --> E[HMAC-SHA256 Sign]
    E --> F["encrypted:base64(salt + iv + hmac + ciphertext)"]
```

Each encrypted value gets a unique random salt (16 bytes) and IV (16 bytes). Passwords are stored in memory XOR'd with a random pad and securely wiped after use.

## MCP Server

The MCP server implements the [Model Context Protocol](https://modelcontextprotocol.io) over JSON-RPC 2.0 via stdio. It exposes werkfile configuration, execution plans, and optionally job execution as tools for AI assistants. Job output is suppressed in MCP mode to preserve the JSON-RPC stream.

All tool responses are scanned for secrets using [gitleaks](https://github.com/gitleaks/gitleaks) with a custom rule set that detects database connection URLs, passwords, secret environment variables, and JWT tokens. Detected secrets are replaced with `X` characters. If gitleaks is not available, redaction is skipped with a warning.

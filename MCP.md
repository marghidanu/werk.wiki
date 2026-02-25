# MCP Server (Experimental)

> **Warning:** This feature is experimental and subject to change. The API, tool signatures, and behavior may change in future releases without notice.

Werk includes an [MCP](https://modelcontextprotocol.io) (Model Context Protocol) server that allows AI assistants to interact with your werkfile.

## Starting the server

```
werk mcp -c werk.yml
```

Options:

| Flag             | Description                            |
| ---------------- | -------------------------------------- |
| `-c, --config`   | Path to werkfile (default: `werk.yml`) |
| `-x, --cwd`      | Working directory                      |
| `-r, --readonly` | Disable job execution                  |

Use `--readonly` to prevent the AI from executing jobs:

```
werk mcp -c werk.yml --readonly
```

## Integration with MCP hosts

MCP host applications like Claude Desktop, VS Code, and Cursor can auto-discover Werk's MCP server via a `.mcp.json` file in your project root:

```json
{
  "mcpServers": {
    "werk": {
      "command": "werk",
      "args": ["mcp", "-c", "werk.yml"]
    }
  }
}
```

For readonly mode:

```json
{
  "mcpServers": {
    "werk": {
      "command": "werk",
      "args": ["mcp", "-c", "werk.yml", "--readonly"]
    }
  }
}
```

This file is machine-specific and should be added to `.gitignore`.

## Available tools

The MCP server exposes the following tools:

| Tool         | Description                                      |
| ------------ | ------------------------------------------------ |
| `get_config` | Retrieve werkfile configuration summary          |
| `list_jobs`  | List all jobs with descriptions                  |
| `get_job`    | Get details of a specific job                    |
| `get_plan`   | Get execution plan for a target                  |
| `run_job`    | Execute a job target (disabled in readonly mode) |

### get_config

Returns a summary of the werkfile: version, description, max_jobs, job count, job names, and dotenv files.

### list_jobs

Returns an array of all jobs with their name, description, executor type, and dependencies.

### get_job

Parameters:
- `name` (required): The job name

Returns full job details including commands, interpreter, can_fail, and silent settings.

### get_plan

Parameters:
- `target` (optional, default: `main`): The target job

Returns the execution plan as an array of stages, each containing a list of jobs that run in parallel.

### run_job

Parameters:
- `target` (required): The target job to execute
- `variables` (optional): Key-value pairs of environment variables
- `yes` (optional): Set `WERK_YES=true` to auto-confirm prompts
- `max_jobs` (optional): Override the parallel job limit

Returns the full pipeline execution result. Disabled in readonly mode.

## Secret redaction

The MCP server automatically scans all tool responses for secrets and redacts them. This is powered by [gitleaks](https://github.com/gitleaks/gitleaks) and detects common patterns like:

- Database connection URLs with credentials
- Passwords and passphrases
- Environment variables containing secrets (`*_PASSWORD`, `*_SECRET`, `*_TOKEN`)
- JWT tokens

Detected secrets are replaced with `X` characters. If gitleaks is not installed, redaction is skipped with a warning.

## Security

> **Important:** The MCP server grants an AI assistant access to your werkfile and, in full mode, the ability to execute arbitrary jobs on your behalf. **You are solely responsible for how you configure and expose this feature.** Werk provides redaction and readonly mode as safeguards, but they are not guarantees.

- Secret redaction is based on pattern matching and **will not catch all secrets**. Custom formats, non-standard variable names, or application-specific tokens may go undetected. Do not rely on redaction as your sole security measure.
- Always use `--readonly` when exposing Werk to untrusted MCP clients.
- Never store secrets directly in your werkfile. Use encrypted dotenv files or environment variables.
- Review tool responses before sharing them externally.
- Consider what commands are available in your werkfile — in full mode, the AI assistant can execute any job.

## Limitations

- Encrypted dotenv files are not supported (no TTY for password prompts)
- Job output is suppressed to preserve the JSON-RPC stream
- All tool responses are redacted for secrets via gitleaks

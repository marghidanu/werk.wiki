# FAQ

### What happens if I have a circular dependency?

Werk detects circular dependencies during plan generation and will refuse to run, displaying an error message.

### Can I run a single job without its dependencies?

No. Werk always resolves and runs the full dependency chain. This ensures jobs execute in a consistent environment.

### How does Werk determine parallelism?

The scheduler groups independent jobs into stages. Jobs within a stage have no dependencies on each other and run concurrently. The maximum number of parallel jobs defaults to the number of CPU cores, but can be overridden with `-j` or `max_jobs` in the werkfile.

### Do I need Docker installed to use Werk?

No. Docker is only required if you use the `docker` executor in your jobs. The `local` executor works without Docker.

### Do I need gitleaks installed?

No. If gitleaks is not found, Werk will skip secret redaction and log a warning. It is recommended for production use to prevent accidental secret exposure in logs.

### Can I use encrypted dotenv files with the MCP server?

No. The MCP server runs non-interactively and cannot prompt for vault passwords. Use plaintext dotenv files or pass variables directly when using MCP.

### Can I run Docker jobs when Werk itself runs in a container?

Yes. Mount the Docker socket into the Werk container:

```
docker run --rm \
  -v $(pwd):/opt/workspace \
  -v /var/run/docker.sock:/var/run/docker.sock \
  ghcr.io/marghidanu/werk run
```

This gives the Werk container access to the host's Docker daemon, allowing `docker` executor jobs to create sibling containers.

### What shell does the local executor use?

By default, `/bin/sh`. You can override this per job with the `interpreter` property.

### How do I force sequential execution?

Set the maximum parallel jobs to 1:

```
werk run -j 1
```

### What does `-j 0` do?

It defaults to the number of CPU cores on your machine. This is also the default when `-j` is not specified.

### What happens if a job has no commands?

It becomes an umbrella job — it runs its dependencies but does nothing itself. This is useful for grouping related jobs under a single target (e.g., a `qa` job that depends on `lint` and `test`).

### How are commands executed?

All commands in a job are concatenated and executed as a single shell invocation with `-c`. This means they share state (variables, working directory changes) within the same job.

### Can I re-encrypt an already encrypted file?

Yes. Running `werk vault encrypt` on a file that is partially or fully encrypted is safe — already-encrypted values are skipped and reported.

### Can I use the same password for multiple encrypted dotenv files?

Yes, and Werk makes this seamless. When loading multiple encrypted dotenv files during a pipeline run, Werk caches passwords and tries them automatically on subsequent files. If they share the same password, you'll only be prompted once.

### What happens when I press Ctrl-C?

Werk handles `SIGINT` (Ctrl-C) and `SIGTERM` gracefully. All running executors are terminated immediately and the pipeline exits with code 1. For Docker jobs, a stop signal is sent to running containers, and they are force-removed during cleanup.

### Can I read the werkfile from stdin?

Yes. Both `run` and `plan` support the `--stdin` flag:

```
cat werk.yml | werk run --stdin
```

This is useful in CI pipelines or when generating werkfiles dynamically.

### How do I pass multiple environment variables?

Repeat the `-e` flag:

```
werk run deploy -e ENV=production -e VERSION=1.2.3 -e REGION=us-east-1
```

### Where do Docker jobs run commands?

The working directory (specified with `-x`, default: `.`) is mounted inside the container at `/opt/workspace`. All commands run inside that directory.

### Can I filter running Werk containers with Docker?

Yes. Werk labels every container with `com.stuffo.werk.name` and `com.stuffo.werk.session_id`:

```
docker ps --filter label=com.stuffo.werk.name=build
```

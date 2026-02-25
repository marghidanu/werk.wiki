# Philosophy

## Design principles

**Simple by design.** A werkfile should be readable at a glance: you open it, you understand what it does, and you move on. If you already know YAML and shell commands, you already know Werk.

**Minimal headspace.** You shouldn't need to re-read documentation every time you touch a pipeline. Werk has a small surface area on purpose: a handful of concepts (jobs, dependencies, variables, executors) that compose naturally without surprises.

**Local first.** Your machine is fast, your feedback loop should be too. Werk is designed to run pipelines locally before code ever reaches a remote CI system. By the time you push, you already know it works.

## Why local CI?

Most teams rely on remote CI services like GitHub Actions, GitLab CI, or Jenkins. These work well for automated checks on push, but they come with trade-offs:

- **Slow feedback loops**: you push, wait for a runner, wait for the build, and then find out something is broken. Minutes wasted on every cycle.
- **Poor runner performance**: shared CI runners are often underpowered compared to your local machine.
- **Hard to debug**: reproducing CI failures locally usually means guessing, copying commands, and hoping the environment matches.
- **Configuration drift**: CI pipelines are defined in one format, local scripts in another. What works locally doesn't always work in CI, and vice versa.

Local CI flips this model. You define your pipeline once in a `werk.yml` file and run it on your machine before pushing:

```
werk run
```

Your lint, test, and build steps run locally with the same dependency graph, parallelism, and failure behavior they would have anywhere else. You catch issues in seconds, not minutes. When you do push, you already know it works.

This doesn't replace remote CI, it complements it. Remote CI remains the source of truth for your main branch. But local CI means you stop treating the remote pipeline as your first line of defense and start treating it as your last.

## How is Werk different from Make?

Make is a build tool designed around file targets and timestamps: it rebuilds outputs when inputs change. Werk is a pipeline runner designed around job orchestration. Key differences:

- **No file targets**: Werk runs commands, not file transformations. There's no timestamp-based staleness check.
- **Automatic parallelism**: Werk analyzes the dependency graph and runs independent jobs concurrently. Make requires explicit `-j` and correct dependency declarations to parallelize safely.
- **Docker executor**: jobs can run inside containers natively, with automatic image pulling and volume mounting. Make has no concept of execution environments.
- **Built-in vault**: encrypted secrets in dotenv files, with password caching across files.
- **YAML configuration**: no tab-sensitivity, no shell quoting surprises, no implicit rules.
- **Execution reports**: structured output showing job status, timing, and exit codes.

If you need file-level incremental builds, Make is the right tool. If you need to orchestrate tasks like linting, testing, building, and deploying with dependencies and parallelism, Werk is a better fit.

# Werk

Werk is a command-line tool for defining and running job pipelines locally. Think of it as CI/CD for your local machine.

## Features

- **Declarative pipelines**: define jobs, dependencies, and variables in a single YAML file
- **Automatic parallelism**: independent jobs run concurrently, respecting the dependency graph
- **Local and Docker executors**: run commands on the host or inside containers
- **Built-in vault**: encrypt sensitive values in dotenv files with AES-256
- **Execution reports**: see exactly what ran, how long it took, and what failed
- **MCP server**: expose your pipeline to AI assistants via the Model Context Protocol

## Getting started

Head over to the [Installation](Installation) page to install Werk, then follow the [Guide](Guide) to create your first pipeline.

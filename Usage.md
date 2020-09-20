## Getting started

Let's start by creating a simple task in a file called werk.yml with the following content:

```yaml
version: "1"

jobs:
  main:
    description: "Hello, world."
    commands:
      - echo "Hello world!"
```

Now we can go to the terminal and change into the directory containing the werk.yml file. Let's execute the task and check the output:

```
> werk run main
```

As you can see, we execute the run subcommand with and the job name (main); this is called the target job.

## Defining tasks

## Variables

## Task dependencies

## Verbosity

## Execution

### Plan

### Report

## Executors
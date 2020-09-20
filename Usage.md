## Getting started

Let's start by creating a simple job in a file called **werk.yml** with the following content:

```yaml
version: "1"

jobs:
  main:
    description: "Hello, world."
    commands:
      - echo "Hello world!"
```

Now we can go to the terminal and change into the directory containing the **werk.yml** file. Let's execute the job and check the output:

```
werk run main
```

As you can see, we execute the **run** subcommand with and the job name (main); this is called the target job. "main" is the default target job, so you can execute the job by omitting the job name in this case, see the example below:

```
werk run
```

## Defining jobs

Let's focus on a more practical example from here on. Let's say we want to add jobs for building a Crystal project.

## Variables

## Task dependencies

* The dependency graph
* Topological sort
* Parallel job execution

## Verbosity

## Execution

### Executors

### Plan

```
werk plan main
```

### Report

**WIP**
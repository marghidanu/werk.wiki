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

Let's focus on a more practical example from here on. Let's say we want to add jobs for building a Crystal project. There are several steps involved in doing this; for instance, before doing the final build, we must ensure that the code is formatted correctly and that the linter and test suite have passed without errors. Only then we can do the final build. Ok, let's put these steps together and see how the configuration looks like.

```yaml
version: "1"

jobs:
  main:
    commands:
      - shards build

  format:
    commands:
      - crystal tool format --check

  lint:
    commands:
      - ameba

  test:
    commands:
      - crystal spec

  docs:
    commands:
      - crystal docs
      - open docs/index.html
```

## Variables

## Task dependencies

## Verbosity

Not all jobs have a relevant output. In case you want to disable it, you can do so in the job's definition. Let's look at a simple example:

```yaml
version: "1"

jobs:
  main:
    commands:
      - echo "This"
      - echo "...and that"
    silent: true
    needs:
      - other
  
  other:
    commands:
      - echo "Other"
```

## Execution

* The dependency graph
* Topological sort
* Parallel job execution

### Executors

### Plan

```
werk plan main
```

### Report

**WIP**
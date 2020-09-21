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

Let's focus on a more practical example from here on. Let's say we want to add jobs for building a Crystal project. There are several steps involved in doing this; for instance, before doing the final build, we must ensure that the code is formatted correctly and that the linter and test suite have passed without errors. Only then we can do the final build. Ok, let's put these steps together and see how the configuration looks.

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
Now that we have a few jobs defined, we can start running them in the command line, examples below:

```
werk run test
....

werk run lint
...
```
Well, you get the idea. But how can we run the main job after the lint, format, and test jobs? Preferably we want to run the build job but automatically trigger the rest of them. The answer is in the next section, so let's take a look at that.

## Dependencies

To trigger the build job last, we need to tell it that it depends on the format, lint, and test jobs. We can do that easily by adding the needs property to the job definition. You can do this between all the jobs but make sure you don't end up having circular dependencies.  Even if you do, it's not a problem since Werk can automatically detect that for you and reject the execution.

```yaml
main:
  commands:
    - shards build
  needs:
    - format
    - lint
    - test
```
With this adjustment in place, you can run the build job, and werk will figure out the execution plan, determine which jobs can run in parallel, and execute them for you in the right order. 

```
werk run
```
You can still run all the tasks independently if you want to.

## Failure

It might be that in some cases, we don't care if a job has failed, and we want to allow execution to continue.  Looking at our example, I can say that I don't care that much if the format job fails as long as the build succeeds. We can fix this quickly by adding the "can_fail" property to the job definition like this:

```yaml
format:
  commands:
    - crystal tool format --check
  can_fail: true
```
If the job fails during the execution, a warning will be issued, but the execution flow will continue.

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

## Variables

## Execution report

**WIP**
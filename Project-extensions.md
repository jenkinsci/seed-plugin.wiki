In some contexts, some additional steps might need to be added in order to setup additional tools (like setting up an environment) when generating a project.

## Configuration

The list of project extensions is defined using the [_Extra DSL for project generation_ parameter](Configuration).
It defines a [Jenkins Job DSL](https://github.com/jenkinsci/job-dsl-plugin) snippet which will be injected in the
generated project seed job.

## Example

**TODO Screenshot **

Declare an extension and a class which refers to it:

```yaml
extensions:
  - id: shell
    dsl: |
      steps {
         shell "echo Run in the project seed"
      }
classes:
   - id: my-class
     project-seed-extensions:
        - shell
```

The DSL snippet defines a simple sample step.

> [Remember](Generation) that `SEED_PROJECT`, `SEED_BRANCH` and `BRANCH` are injected as environment variables in the branch seed job.

## See also

* [Pipeline generation](Generation)
* [Extensions](Extensions)

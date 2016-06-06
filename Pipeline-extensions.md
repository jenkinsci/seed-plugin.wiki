By default, the generated _branch seed_ job just creates the [branch pipeline](Generation).

In some contexts, some additional steps might need to be added in order to setup additional tools for the branch (like instantiating an [Ontrack template](https://github.com/nemerosa/ontrack) for example).

> Note that the preferred way to perform such actions is to make them part of the [pipeline definition](Generation).

## Configuration

The list of pipeline extensions is defined using the [_Extra DSL for pipeline generation_ parameter](Configuration).
It defines a [Jenkins Job DSL](https://github.com/jenkinsci/job-dsl-plugin) snippet which will be injected in the
generated project seed job.

## Example

**TODO Screenshot **

```yaml
extensions:
  - id: ontrack
    dsl: |
      configure { node ->
          node / 'builders' / 'net.nemerosa.ontrack.jenkins.OntrackDSLStep' {
             'usingText' true
             'scriptText' "ontrack.branch(SEED_PROJECT, 'template').instance(SEED_BRANCH, [branch: BRANCH])"
             'injectEnvironment' 'SEED_PROJECT,SEED_BRANCH,BRANCH'
             'injectProperties' ''
             'ontrackLog' true
          }
      }
classes:
   - id: ontrack
     pipeline-generator-extensions:
        - ontrack
```

> [Remember](Generation) that `SEED_PROJECT`, `SEED_BRANCH` and `BRANCH` are injected as environment variables in the branch seed job.

## See also

* [Pipeline generation](Generation)
* [Extensions](Extensions)

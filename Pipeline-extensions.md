By default, the generated _branch seed_ job just creates the [branch pipeline](Generation).

In some contexts, some additional steps might need to be added in order to perform some additional Migration of web hooks for the branch.

> Note that the preferred way to perform such actions is to make them part of the [pipeline definition](Generation).

## Configuration

The list of pipeline extensions is defined using the [_Extra DSL for pipeline generation_ parameter](Configuration).
It defines a [Jenkins Job DSL](https://github.com/jenkinsci/job-dsl-plugin) snippet which will be injected in the
generated project seed job.

## Example

![Pipeline extension](extension-pipeline.png)

> [Remember](Generation) that `SEED_PROJECT`, `SEED_BRANCH` and `BRANCH` are injected as environment variables in the branch seed job.

## See also

* [Pipeline generation](Generation)
* [Extensions](Extensions)

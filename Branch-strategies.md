A _branch strategy_ defines how the seed jobs for a project are structured.

The default branch strategy, identified by `seed`, defines:

* the _project seed_ to be available in `project/project-seed` where `project` is the `name` of the project
* the _branch seed_ to be available in `project/project-branch/project-branch-seed`, where `project` is the `name` of the project and `branch` is the _normalised_ branch name
* the _branch pipeline start_ to be available at `project/project-branch/project-branch-build`, where `project` is the `name` of the project and `branch` is the _normalised_ branch name

The _normalised_ branch name is the name of the branch without any special character.

## Default strategy parameters

> The following parameters must be provided by the project or its class(es).

Job paths:

* `seed` defines the path to the _project seed_. It defaults to `project/project-seed` where `project` is the `name` of the project
* `pipeline-seed` defines the path to a _branch seed_ job. It defaults to `project/project-branch/project-branch-seed`, where `project` is the `name` of the project and `branch` is the _normalised_ branch name
* `pipeline-start` defines the path to a _branch pipeline_ start job. It defaults to `project/project-branch/project-branch-build`, where `project` is the `name` of the project and `branch` is the _normalised_ branch name

Behaviour parameters:

* `pipeline-delete` - defaults to `yes` - if `yes`, the whole branch folder (seed + pipeline jobs) is deleted. If `no`, only the branch seed job is deleted.
* `pipeline-auto` - defaults to `yes` - if `yes`, the branch pipeline is regenerated if a [`seed` event](Triggering) is received. If `no`, the pipeline has to be generated manually.
* `pipeline-trigger` - defaults to `yes` - if `yes`, the branch pipeline is started if a [`push` event](Triggering) is received for this branch. If `no`, the pipeline has to be started manually or by any other mean (polling, etc.)

Additional parameters:

* `pipeline-commit` - name of the parameter which contains the commit or revision information to pass to the branch pipeline starting job. It defaults to `COMMIT` and will contain a Git commit or a Subversion revision for example.

## Custom strategies

The default `seed` strategy can be configured at project or class level but the paths are hard coded and do not make for an easy reuse.

To get more flexibility, one can define a custom strategy and define _patterns_ for the paths.

A custom strategy is declared in the [`strategies` section] of the configuration, with the following parameters:

* `id` - required - identifier for the strategy
* `seed-expression` - defaults to `${project}/${project}-seed` - path to the project seed
* `branch-seed-expression` - defaults to `${project}/${project}-*/${project}-*-seed` - path to the branch seed, where `*` is replaced at runtime by the branch name
* `branch-start-expression` - defaults to `${project}/${project}-*/${project}-*-build` - path to the start job of a branch pipeline, where `*` is replaced at runtime by the branch name
* `branch-name-expression` - defaults to `${branch}` - defines how to format the branch name when defining a job path
* `branch-name-prefixes` - empty by default - list of prefixes to remove from the branch names when normalising a branch. For a Subversion project, it should be set to `branches/`
* `commit-parameter` - defaults to `COMMIT` - name of the parameter which contains the commit or revision information to pass to the branch pipeline starting job

In all expressions, the following replacements are taken into account:

* `${PROJECT}` or `${BRANCH}` - name of the project or the branch in `UPPERCASE`
* `${PROJECT_}` or `${BRANCH_}` - name of the project or the branch in `UPPERCASE` and dashes (`-`) are replaced by underscores (`_`)
* `${project}` or `${branch}` - name of the project or the branch in `lowercase`
* `${Project}` or `${Branch}` - name of the project or the branch, capitalised
* any other unsupported replacement expression will be left as is

## Example

```yaml
strategies:
  - id: custom
    seed-expression: "${PROJECT}/${PROJECT}_GENERATOR"
    branch-seed-expression: "${PROJECT}/${PROJECT}_*/${PROJECT}_*_GENERATOR"
    branch-start-expression: "${PROJECT}/${PROJECT}_*/${PROJECT}_*_010_BUILD"
    branch-name-expression: "${BRANCH}"
    branch-name-prefixes:
      - "branches/"
    commit-parameter: "REVISION"
classes:
   - id: custom-pipeline
     branch-strategy: custom
projects:
   - id: test
     project-class: custom-pipeline
```

The `custom-pipeline` defines a class of projects using the `custom` branch strategy, where all paths are defined using uppercase and underscores as separators, using `GENERATOR` instead of the `seed` suffix. The projects are Subversion based and the commit parameter is set to `REVISION` and the `branches/` prefix is removed from SCM branch paths for the normalisation of the branch name.

## See also

* [Configuration](Configuration)
* [Branch strategies loaders](Branch strategies loaders)
* [Extensions](Extensions)

In some contexts, some additional steps might need to be added in order to setup additional tools for the project (like setting up an environment).

## Configuration

The list of project extensions is defined at global level, at class level or at project level, using the `extensions` list. Each item in this list must have:

* an `id` which uniquely identifies the extension
* a `dsl` string which contains the [DSL fragment](https://wiki.jenkins-ci.org/display/JENKINS/Job+DSL+Plugin) to insert into the project seed job

> You can use the YAML "|" to introduce the DSL fragment, in order to be able to type it without any indentation problem (see example below).

A project or a project class can then refer to this extension ID in the `project-seed-extensions` list. Several extensions can be referred to.

## Example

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

> Note the usage of the [YAML](http://yaml.org/) construct "|" which indicates a raw piece of text.

The DSL snippet defines a simple sample step.

> [Remember](Generation) that `SEED_PROJECT`, `SEED_BRANCH` and `BRANCH` are injected as environment variables in the branch seed job.

In order to activate this extension:

* either your project defines this class in the Seed configuration, like:

```yaml
...
projects:
   - id: yourproject
     project-class: my-class
```

* either the `PROJECT_CLASS` parameter is passed to the Seed job, containing the `my-class` value.

## See also

* [Pipeline generation](Generation)
* [Extensions](Extensions)

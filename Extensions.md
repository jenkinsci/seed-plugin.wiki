The Seed plug-in defines several extension points.

## Adding steps to the root seed job

The [Docker](Docker) image provided by the Seed plug-in has a predefined _seed_ job, but in most of the cases, you'll [define yourselves](Installation) this _seed_ job using a _Project seed generator_ build step.

You are free to define any other additional step you need in this job, and/or to define several types of seed jobs.

## Adding steps to the branch seed job

See the [pipeline extensions documentation](Pipeline extensions) to know how to have specific steps added to a branch seed job.

## Adding steps to the project seed job

See the [project extensions documentation](Project extensions) to know how to have specific steps added to a project seed job.

## Jenkins extension points

### Branch strategies

See [Branch strategies](Branch strategies).

### Branch strategies loaders

See [Branch strategies loaders](Branch strategies loaders).

### Branch additional parameters

By default, the _branch seed_ and the underlying _branch pipeline generator_ are passed only the default Seed parameters, like `BRANCH` and `SEED_BRANCH`.

It is possible to allow for additional parameters which are entered at _project seed_ level and then propagated at lower levels.

This is done at [configuration](Configuration) level - by declaring `branch-parameters` at project, class or global level. Each parameter is a name and a description. Parameters will be entered as string parameters.

For example:

```yaml
classes:
   - id: my-class
     branch-parameters:
        BRANCH_PARAM: Additional parameter
```

For a project using the `my-class` class, when its _project seed_ job is fired, an additional parameter `BRANCH_PARAM` will be requested, on top of the Seed default `BRANCH` parameter.

This `BRANCH_PARAM` value will be available in the _branch seed_ parameter and also in the pipeline script, like in `seed/seed.groovy`.

### Branch SCM path

See [Branch SCM path](Branch SCM path).

### connectors

By default, only [GitHub WebHooks](GitHub) and [HTTP](HTTP) connectors are supported, but custom ones can be added. See the [connector documentation](Connectors) for more information.

### Additional SCM support

> To be implemented and documented. At the moment, only Git and Subversion are supported out of the box.

## See also

* [Installation](Installation)
* [Development](Development)
* [Connectors](Connectors)
* [Pipeline extensions](Pipeline extensions)
* [Pipeline library](Pipeline library)

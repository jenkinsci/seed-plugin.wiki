The Seed plug-in defines several extension points.

## Adding steps to the root seed job

The [Docker](Docker) image provided by the Seed plug-in has a predefined _seed_ job, but in most of the cases, you'll [define yourselves](Installation) this _seed_ job using a _Project seed generator_ build step.

You are free to define any other additional step you need in this job, and/or to define several types of seed jobs.

## Adding steps to the branch seed job

See the [pipeline extensions documentation](Pipeline extensions) to know how to have specific steps added to a branch seed job.

## Jenkins extension points

### Branch strategies

> To be documented

### Branch strategies loaders

> To be documented

### Additional SCM support

> To be implemented and documented

## See also

* [Installation](Installation)
* [Development](Development)
* [Pipeline extensions](Pipeline extensions)
* [Pipeline library](Pipeline library)

Seed plug-in installation
=========================

Install the Seed plug-in like any other plug-in. It relies on several plug-ins
and those will be installed if not present.

As soon as installed, it's ready to be used, with some default [settings](Configuration).

## Creating a seed job

Unless you use the predefined [Seed Docker image](Docker) to create your Jenkins instance, you'll have to create your seed job yourself.

> You can create as many seed jobs as you need, with different parameters.

Create a _Freestyle project_ job, using any name  - but I think _seed_ is a good name.

* a typical seed project will have parameters. Not all of them are required, according to your needs. Typical parameters will be:
  * `PROJECT` - the ID of the project to create a project seed for
  * `PROJECT_SCM_URL` - the SVN or Git URL of the project
  * `PROJECT_SCM_CREDENTIALS` - UUID of the Jenkins credentials to use (see [SCM credentials](SCM credentials))
  * less typical parameters are:
    * `PROJECT_CLASS` - the additional [project class](Configuration) to apply to your projet's configuration
    * `PROJECT_SCM_TYPE` - the type of SCM to use (`git` or `svn`) if variable from one project to the other
* add a _Project seed generator_ build step where fields are defined directly or using parameters. For example:

![Seed configuration](Config_Seed.png)

In this sample, the SCM type is fixed to `git` while all other values depend on the parameters of the job.

## See also

* [Configuration](Configuration) - how to define some global parameters to control the naming strategies or additional behaviours
* [SCM credentials](SCM credentials) - how to manage the SCM credentials for the seed jobs
* [Extensions](Extensions) - how to extend the seed plugin

Start by [installing](Installation) the Seed plug-in in your Jenkins instance.

> The rest of the page shows you how to define a _seed_ job for a whole class projects hosted at [GitHub](GitHub) and driven through [GitHub hooks](Triggering).

> Any number of seed jobs, for different purposes and classes of projects can be created.

> The whole configuration settings are described in the [Configuration](Configuration) page.

## Seed job

Create a free style `seed` project:

![Seed project](tutorial-seed-creation.png)

Create two parameters:

![Seed parameters](tutorial-seed-parameters.png)

Add a small Groovy script to extract the project name from the GitHub full name:

![Seed GitHub full name](tutorial-seed-github-full-name.png)

> Of course, this is not required, and you could also do the opposite, like adding a prefix to the project name in order to get the full GitHub name, or ask the user to enter both parameters. It is up to you.

Add a _Project generation step_, configure the _Project data_ and leave all the other parameters with their default values:

![Seed project generation step](tutorial-seed-project-generation-step.png)

Save the `seed` job.

## Bootstrap a project

> In the samples below, I'm using a fictitious `nemerosa/my-project` GitHub project.

Run the `seed` job with the following parameters:

* `GITHUB_PROJECT` is obviously the GitHub full name of the project: `nemerosa/my-project`
* `GITHUB_TOKEN` is a secret token that you need to generate and to use in the hooks of the GitHub repository. See the [GitHub configuration](GitHub) page for more details.

> Do not forget to [enable and configure]() the service hooks for your [GitHub repository](GitHub).

This will create a `my-project` folder which contains one `my-project-seed` job.

## Preparing the pipeline definition

The branches for which a pipeline must be generated must contain some [pipeline description files](Generation):

* a `seed/seed.groovy` file which describes the pipeline using the [Jenkins Job DSL](https://wiki.jenkins-ci.org/display/JENKINS/Job+DSL+Plugin)
* OR a `seed/seed.properties` file which refers to and configures an external pipeline library
* OR a combination of both

> See the [Generation](Generation) page for more information about the pipeline description files.

For this sample, we'll start with a very simple file. Just add in your project, in a test branch for example, a `seed/seed.groovy` file with the following content:

```groovy
job("${SEED_PROJECT}-${SEED_BRANCH}-build") {
   description "Building the ${BRANCH} branch."
   parameters {
      stringParam('COMMIT', 'HEAD', 'Commit to build')
   }
   scm {
      git {
         remote {
             url PROJECT_SCM_URL
             branch '${COMMIT}'
         }
         extensions {
             wipeOutWorkspace()
             localBranch BRANCH
         }
      }
   }
   steps {
      shell "Look! I'm building ${BRANCH}!"
   }
}
```

Commit and push this file on GitHub before generating the pipeline.

> Since the pipeline description files are committed together with the code, they will shared and merged with other branches like any other piece of code.

## Generating a branch

Now that your branch, let's call it `feature/test` and the , does contain the pipeline descriptor files, we can generate a pipeline for it.

Run the _project seed_ job with the branch name as a parameter.

With `feature/test` as a branch name, this would:

* create a `my-project/my-project-feature-test` folder
* which contains a `my-project-feature-test-seed` job
* which is triggered [automatically](Configuration)
* and creates a `my-project-feature-test-build` job

## Updating a branch

If you want to trigger the build upon pipeline (re)generation, you can update the `seed.groovy` file and add:

```groovy
queue "${SEED_PROJECT}-${SEED_BRANCH}-build"
```

Commit and push. If the GitHub repository has been correctly [configured](GitHub), the branch pipeline will be automatically be regenerated and the `build` job will be triggered automatically.

## Triggering a pipeline run

If the GitHub repository has been correctly [configured](GitHub), any time there is a _push_ event in the repository, the `build` job will be triggered automatically for the corresponding branch.

## Deleting a branch

If the GitHub repository has been correctly [configured](GitHub), if the branch is deleted in the GitHub repository, the corresponding pipeline will be deleted.

## See also

* [Installation](Installation)
* [Configuration](Configuration)
* [Generation of pipelines](Generation)
* [Triggering of pipelines](Triggering)
* [Development](Development)
* [Extensions](Extensions)

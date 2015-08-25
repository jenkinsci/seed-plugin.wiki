Testing
=======

## Unit tests

Running the unit tests:

```bash
./gradlew clean build
```

## Acceptance tests

Running the acceptance tests with a local instance of Docker:

1. the `nemerosa/seed` image is built
1. a `nemerosa/seed` container is created and runs on an arbitrary port
1. the acceptance tests are run against this container
1. the container is removed

```bash
./gradlew clean localDockerAcceptanceTest
```

By default, the Docker host is assumed to run locally. If using the Docker machine, you can set the Docker host using:

```bash
./gradlew clean localDockerAcceptanceTest \
   -PjenkinsHost=`docker-machine ip`
```

You can also run the acceptance tests against an arbitrary running Jenkins instance, without relying on Docker build first.
For example, if the Jenkins instance to test is located at https://test.com:8080

```bash
./gradlew clean localDockerAcceptanceTest \
   -P jenkinsScheme=https \
   -PjenkinsHost=test.com \
   -PjenkinsPort=8080
```

> Note that the full URL is not supported yet but will be.

All acceptance tests are located in the `net.nemerosa.seed.acceptance` package and are active only
if the `jenkinsUrl` system property is set.

## Running the test from the IDE

Running the tests from within your IDE will automatically skip the tests which rely on a Jenkins instance being available (`jenkinsUrl` system property). When running the Gradle `localDockerAcceptanceTest` task, this Jenkins instance is automatically set up using a Docker container.

You can prepare a Jenkins instance suitable for tests by running the following Gradle task:

```bash
./gradlew dockerPrepareTestEnv
```

or when using the Docker machine (`build` being the name of your machine):

```bash
./gradlew dockerPrepareTestEnv -PjenkinsHost=`docker-machine ip build`
```

This create a Docker container which:

* runs Jenkins configured with the Seed plugin
* runs a Subversion for integration tests

When running your tests, add the following system property:

```
-DjenkinsUrl=http://192.168.99.100:32769
```

with the IP of your Docker host and the port assigned to 8080 in the `nemerosa/seed` container.

:warning: After this has been done, your IDE classes must be rebuilt because it is likely the classes have been touched. _Build > Rebuild Project_ in Intellij for example.

## See also

* [Development](Development)

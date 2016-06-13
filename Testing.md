Testing
=======

Running the tests is as simple as:

```bash
./gradlew clean build
```

When running the tests _inside_ an IDE, you first have to run the following Gradle tasks:

```bash
./gradlew resolveTestDependencies copyPipelineDemo
```

This will:

1. download the needed support Jenkins plugins
1. prepare the sample pipeline library needed for some tests

## See also

* [Development](Development)

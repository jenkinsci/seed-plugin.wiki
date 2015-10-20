The Seed plug-in is configured using a YAML structure, provided using:

* a file
* or a URL
* or a direct content

in the Jenkins global settings:

![Seed configuration](Configure_System.png)

## Overview

This global configuration must not be confused with the [generation configuration](Generation), stored at branch level, to configure the actual generation of pipelines.

This is explained by the figure below:

![Configuration overview](Overview_Configuration.png)

The YAML settings will be used to configure the projects and their branch structure, using:
* [naming strategies](Branch strategies) for the folders, the seed jobs and the pipeline starting jobs
* [extensions](Extensions) for the project or branch seed jobs

On the other hand, the pipeline generation configuration is done using a `seed.groovy` or `seed.properties` file, stored directly in the branch. See the [generation documentation](Generation) for more details.

## Settings

The configuration parameters are available:

* globally - at the root of the YAML file
* for a given section, a project or something else (a class, a strategy, etc.)

For example, the following configuration:

```yaml
github-enabled: no
projects:
   - id: test
     github-enabled: yes
```

disables the [GitHub connector](GitHub) for all projects but for the `test` one.

## Project configuration

By default, any project is automatically configured but this behaviour can be disabled using the `auto-configure` parameter:

```yaml
# Disables auto configuration
# Now, the projects must be explicitely configured
auto-configure: no
```

To configure a project, add an object in the `project` section, with a required `id` field:

```yaml
projects:
   - id: "project"
     # Project configuration
```

Project configuration parameters are listed below. Each of them, but the `id`, the `name` and the `project-class`, can be also configured globally.

Basic parameters:

* `id` - required - not global - unique identifier for the project. For a [GitHub](GitHub) project, it is typically the name of the repository, like `nemerosa/seed`
* `name` - not global - string to use when using the project to generate or trigger seed jobs. By default, it is the part after the last slash in the `id`, like `seed` if `id` is `nemerosa/seed`
* `project-class` - not global - name of a project class to get configuration from (see _Project classes_ below)

Strategy parameters:

* `branch-strategy` - gets the branch strategy to be used. By default, it is set to `seed` and points to the default [branch strategy](Branch strategies). Any other `branch-strategy` must be defined in the `strategies` list (see below).

The selected strategy can be also associated with additional parameters.

## Project classes

The `classes` section declares a list of classes which define common and reuseable parameters. A class can be referred by:

* the `project-class` of a project
* the `project-class` of another class
* a parameter in a seed connector or generator

A class can define any parameter allowed for a project, but for the `name`. Its `id` is used to identify the class itself.

For example:

```yaml
github-enabled: no
classes:
   - id: github
     github-enabled: yes
     github-secret-key: ABCDEF
projects:
   - id: repository/one
     project-class: github
   - id: repository/two
     project-class: github
```

In this sample, projects `one` and `two` are referring to the same `github` class, which defines common parameters for the GitHub connection.

## Branch strategies

[Branch strategies](Branch strategies) define how the seed jobs are structured for a project (folder and job names).

If the default `seed` branch strategy is not used, additional ones can be configured in the `strategies` section and referred to using the `branch-strategy` parameter in a project or a class.

For example:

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

In this sample, the `test` project uses the `custom` branch strategy, which defines a different naming strategy for the seed jobs. See "[Branch strategies](Branch strategies)" for more details.

## Project cached configuration

Once a project has been seeded - its folder and seed job have been created - its actual configuration is saved in Jenkins and will be retrieved from this cache for all subsequent operations:

* branch generation
* branch pipeline generation
* triggering

This allows the project configuration to be isolated from any change occuring in the global configuration.

In order to realign the project with the global configuration, regenerate the project, and branches which need to be aligned as well.

> The only parameters which are not cached are the secret keys used for the [trigger connectors](Triggering).

## Default configuration

If no YAML is defined, this is still a valid configuration. Default parameters are:

* projects are automatically configured using the project ID given to the seed connectors or generators
* the default [branch strategy](Branch strategies) is `seed`
* [HTTP](HTTP) and [GitHub](GitHub) connectors are automatically configured and not secured

## Configuration parameters

See [Configuration parameters](Configuration parameters) for the list of all configuration parameters.

## See also

* [Installation](Installation)
* [Authorisations](Authorisations)
* [Branch strategies](Branch strategies)

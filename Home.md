Seed Jenkins plug-in
====================

The Seed project aims to help automating the generation and management of pipelines
for branches of a project in Jenkins.

This allows a separation a responsibilities:

![Overview teams](https://raw.githubusercontent.com/wiki/jenkinsci/seed-plugin/TeamWork.png)

* the Jenkins team designs and tests pipeline libraries...
* the development teams use and configure those pipeline libraries for their projects.

Its behaviour is illustrated by the diagram below:

![Implementation overview](https://raw.githubusercontent.com/wiki/jenkinsci/seed-plugin/ImplementationOverview.png)

* having an initial _Seed_ job to generate/update _Project seed_ jobs
* each project is hold in its own [folder](https://wiki.jenkins-ci.org/display/JENKINS/CloudBees+Folders+Plugin)
* the _Project seed_ job is used to generate/update one _Branch seed_ job for a given branch
* each branch is hold in its own [folder](https://wiki.jenkins-ci.org/display/JENKINS/CloudBees+Folders+Plugin)
* the _Branch seed_ job is used to generate/update the pipeline for the branch

Those jobs can be triggered automatically when some _events_ are received on some _connectors_. Two connectors are supported by default: [GitHub WebHooks](GitHub) and [HTTP](HTTP). Other can be added using [extensions](Extensions).

Note that the names and contents of the different levels of seed jobs can be configured to suit your needs.

See the following sections for more information:

* [Installation](Installation) - how get started
* [Configuration](Configuration)
* [Generation of pipelines](Generation)
* [Triggering of pipelines](Triggering)
* [Development](Development)
* [Extensions](Extensions)
* [BruJUG presentation](http://www.slideshare.net/DamienCoraboeuf/brujug-jenkins-pipeline-scalability)

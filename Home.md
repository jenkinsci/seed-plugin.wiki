Seed Jenkins plug-in
====================

The Seed project aims to help automating the generation and management of pipelines
for branches of a project in Jenkins.

Quick links:

* [[Quick start]]
* [[Migration from 0.x]]

Before diving into the documentation, you can also watch the following video material:

* [Jenkins User Conference, London, June 2015](https://www.youtube.com/watch?v=DC6e9mhYOg8)
* [BruJUG presentation, Brussels, March 2016](http://www.slideshare.net/DamienCoraboeuf/brujug-jenkins-pipeline-scalability)
* [All Day DevOps 2016](https://devops.com/one-team-5000-jobs-life-devops-jungle/)

The Seed plug-in allows a separation a responsibilities:

![Overview teams](https://raw.githubusercontent.com/wiki/jenkinsci/seed-plugin/home-teamwork.png)

* the Jenkins team designs and tests pipeline libraries...
* the development teams use and configure those pipeline libraries for their projects.

Its behaviour is illustrated by the diagram below:

![Implementation overview](https://raw.githubusercontent.com/wiki/jenkinsci/seed-plugin/home-implementation.png)

* having an initial _Seed_ job to generate/update _Project seed_ jobs
* each project is hold in its own [folder](https://wiki.jenkins-ci.org/display/JENKINS/CloudBees+Folders+Plugin)
* the _Project seed_ job is used to generate/update one _Branch seed_ job for a given branch
* each branch is hold in its own [folder](https://wiki.jenkins-ci.org/display/JENKINS/CloudBees+Folders+Plugin)
* the _Branch seed_ job is used to generate/update the pipeline for the branch

Those jobs can be triggered automatically when some _events_ are received on some _connectors_. Three connectors are supported by default: [GitHub WebHooks](GitHub), [BitBucket WebHooks](BitBucket) and [HTTP](HTTP). Other can be added using [extensions](Extensions).

Note that the names and contents of the different levels of seed jobs can be configured to suit your needs.

See the following sections for more information:

* [Installation](Installation)
* [Quick start](Quick start)
* [Configuration](Configuration)
* [Generation of pipelines](Generation)
* [Triggering of pipelines](Triggering)
* [Development](Development)
* [Extensions](Extensions)

> This documentation is suitable for the versions 1.x and 2.x of the Seed plug-in. For the migration from the versions 0.x, please look at this [link](Migration from 0.x).

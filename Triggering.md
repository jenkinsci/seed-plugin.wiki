Triggering of pipelines
=======================

Seed jobs and pipelines are triggered using _events_ on some _connectors_.

## Events

Four events are currently supported by the Seed plug-in.

### Creation of a branch

Whenever a branch is created in a project, the `creation` event is sent, with as a parameter the name of the branch.

The _project seed_ job is triggered for the given branch, in order to create the associated _branch seed_ job.

### Deletion of a branch

Whenever a branch is deleted in a project, the `deletion` event is sent, with as a parameter the name of the branch.

The _branch seed_ job is deleted. The associated pipeline is deleted or not according the [configuration](Configuration.md) of the plug-in.

### Update of Seed files in a branch

Whenever the Seed files are updated in a branch (files under the `/seed` folder), the _branch seed_ job is triggered, in order to regenerate the pipeline, if this [configuration](Configuration.md) parameter is enabled.

### Push on a branch

Whenever some branch files are updated (outside of the Seed files), the branch pipeline start job is triggered.

## Connectors

The way to send events to the Seed Jenkins plug-in can done using _connectors_.

Two connectors are supported, but other ones can be added using [extensions](Extensions.md):

* [HTTP API](connector/HTTP.md)
* [GitHub Web hook](connector/GitHub.md)

## See also

* [Configuration](Configuration.md)

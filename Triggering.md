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

The _branch seed_ job is deleted. The associated pipeline is deleted or not according the [configuration](Configuration) of the plug-in.

### Update of Seed files in a branch

Whenever the Seed files are updated in a branch (files under the `/seed` folder), the _branch seed_ job is triggered, in order to regenerate the pipeline, if this [configuration](Configuration) parameter is enabled.

### Push on a branch

Whenever some branch files are updated (outside of the Seed files), the branch pipeline start job is triggered.

## Connectors

The way to send events to the Seed Jenkins plug-in can done using _connectors_.

Two connectors are supported, but other ones can be added using [extensions](Extensions):

* [HTTP API](HTTP)
* [GitHub Web hook](GitHub)

## Commit to build

When a hook sends a _push_ event, it will also pass the information about the commit to build.

![Commit parameter](triggering-commit-parameter.png)

The Seed plug-in will extract the _commit_ information from the event and pass it to the start of the pipeline using the `COMMIT` job parameter. This is the responsibility of the pipeline start job to use this information (see examples below).

> The `COMMIT` parameter can be changed using the _Event parameter which contains the commit_ [configuration parameter](Configuration) (`REVISION` for a Subversion based project for example).

### Git sample

No specific [configuration](Configuration) is needed at Seed level since the default `COMMIT` parameter sounds like a good default.

A pipeline start job will typically include the following DSL script:

```groovy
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
```

> Note that the `${COMMIT}` is in a single quote string - it must not (and cannot) be resolved at pipeline generation time.

### Subversion sample

In a Subversion based pipeline, it might be a good idea (or not) to replace the `COMMIT` parameter by a `REVISION` one. This is not at all compulsory and using `COMMIT` is just as fine.

To use `REVISION` instead of `COMMIT`, [configure](Configuration) the Seed this way:

![Revision vs Commit](triggering-subversion-revision.png)

A pipeline start job will typically include the following DSL script:

```groovy
scm {
  svn {
      location("${PROJECT_SCM_URL}/${BRANCH}@\${REVISION}") {
          directory '.'
          credentials PROJECT_SCM_CREDENTIALS as String
      }
  }
}
```

> Note the escaping for the `${REVISION}` parameter - this parameter is used only at runtime, and not at pipeline generation time.

## Automatic triggers

By default, triggering the _project seed_ will of course create a _branch seed_ but also trigger the _branch seed_ immediately after its creation.

If you want to disable the branch seed to be fired immediately, you can set the [_Regenerate pipeline when seed files changed_](Configuration) parameter to _No_.

If you want to start the pipeline upon (re)generation, you have to define this behavior directly in the [DSL script or pipeline library](Generation).

## See also

* [Configuration](Configuration)
* [Connectors](Connectors)
* [Generation](Generation)

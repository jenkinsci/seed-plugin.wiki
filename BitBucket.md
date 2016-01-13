BitBucket connector
===================

If configured, the plug-in exposes a [hook for BitBucket](https://confluence.atlassian.com/bitbucket/manage-webhooks-735643732.html) events.

The BitBucket hook is enabled by default and can be activated either at global level or at project level.

## Seed configuration

The `bitbucket-enabled` configuration key is used to enable or not the BitBucket connector, either at global configuration level or at project level.

For example, to disable all BitBucket connectors but for the `test` project, the Seed configuration must look like:

```yaml
bitbucket-enabled: no
projects:
   - id: test
     bitbucket-enabled: yes
```

## BitBucket configuration

On your project BitBucket page, go to the _Settings_ and to the _Webhooks_ section.

In the _Webhooks_ panel, click on the _Add webhook_ button.

Enter any title, like `Seed`.

In the _URL_, enter `http://<jenkins>:<port>/seed-bitbucket/` where `jenkins` is the host name of your Jenkins instance, and `port` its port it runs on. Note also the trailing slash.

You can also disable the SSL verification when needed (not recommended but can be needed while testing on a test Jenkins instance).

Leave _Repository push_ as the default trigger.

When done, click on the `Save` button.

Now, whenever an event happens in your repository, the Seed hook will be called in your Jenkins instance.

## Limitations

* no actual event is sent to Jenkins when a branch is deleted, even if the documentation states so
* the push events do not contain any information about the paths being updated. This does not allow the Seed plug-in to detect a `seed` event based on the paths of the files being impacted by a commit. Instead, the BitBucket connector will rely on a `seed` token (case insensitive) being present in the commit message(s).

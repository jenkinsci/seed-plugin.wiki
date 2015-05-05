GitHub connector
================

If configured, the plug-in exposes a [hook for GitHub](https://developer.github.com/webhooks/) events.

The GitHub hook is enabled by default and can be activated either at global level or at project level.

The GitHub is optionally protected by a token. This token must be configured in the plug-in, either at global level or project level. The same token must be entered in the [GitHub configuration of the web hook](https://developer.github.com/webhooks/securing/).

## Seed configuration

The `github-enabled` configuration key is used to enable or not the GitHub connector, either at global configuration level or at project level.

For example, to disable all GitHub connectors but for the `test` project, the Seed configuration must look like:

```yaml
github-enabled: no
projects:
   - id: test
     github-enabled: yes
```

## GitHub configuration

On your project GitHub page, go to the _Settings_ and to the _Webhooks & Services_ section.

In the _Webhooks_ panel, click on the _Add webhook_ button (your GitHub password might be asked to confirm).

In the _Payload URL_, enter `http://<jenkins>:<port>/seed-github/` where `jenkins` is the host name of your Jenkins instance, and `port` its port it runs on. Note also the trailing slash.

Leave the _Content type_ to `application/json`.

If wished, enter a _security key_ (see below). You can also disable the SSL verification when needed (not recommended but can be needed while testing on a test Jenkins instance).

In the event selection, select _Let me select individual events_ and select the following events:

* `Delete`
* `Create`
* `Push` (selected by default)

When done, click on the `Add webhook` button.

Now, whenever an event happens in your repository, the Seed hook will be called in your Jenkins instance.

## Security

To enable security, generate a secure token using your favourite tool (or look at the [GitHub documentation](https://developer.github.com/webhooks/securing/)) and store it in your Seed configuration. It's better to use a distinct token per project, but nothing prevents you to store it in the global configuration:

```yaml
# Global key (if needed)
github-secret-key: ABCDEF
projects:
   - id: test
     github-secret-key: GHIJKL
```

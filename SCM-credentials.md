In many circumstances, projects and branches will need to provide some credentials in order to access their [SCM](Installation).

## Jenkins credentials

First of all, the credentials must be defined in Jenkins and their UUID or ID must be known.

## Project credentials

SCM credentials are associated with a project when the _Project seed_ is created. Their UUID is available as `PROJECT_SCM_CREDENTIALS` and this variable can be accessed in all [scripts](Generation).

## Configuration

In order to configure the credentials, start by allowing the _Seed_ job to fill the [_Project SCM credentials_ parameter](Configuration):

![SCM Credentials parameter](scm-credentials-parameters.png)

Then parameter can then be used to configure the _Project folder generation_ step:

![SCM Credentials configuration](scm-credentials-configuration.png)

## See also

* [Installation](Installation)
* [Generation](Generation)

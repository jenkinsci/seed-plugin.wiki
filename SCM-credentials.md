In many circumstances, projects and branches will need to provide some credentials in order to access their [SCM](Installation).

## Jenkins credentials

First of all, the credentials must be defined in Jenkins and their UUID must be accessed.

## Project credentials

SCM credentials are associated with a project when the _Project seed_ is created. Their UUID is available as `PROJECT_SCM_CREDENTIALS` and this variable can be accessed in all scripts.

## Configuration

In order to configure the credentials, start by allowing the _Seed_ job to have a credentials parameter:

![Credentials parameters](Seed_Parameter_Credentials.png)

This parameter can then be used to configure the _Project seed generator_ step:

![Seed project generator](Seed_Project_Generator_Credentials.png)

> Note that the [Seed Docker image](Docker) has already a _seed_ job which is configured correctly.

## See also

* [Installation](Installation)
* [Generation](Generation)

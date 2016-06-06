The configuration of a [Seed job](Installation) contains all the needed information
to generate several projects.

## Project parameters

Those parameters are specific to the project being generated and are usually either fixed or provided through [job parameters](Installation).

Parameter | Default | Description
----------|---------|-------------
Project identifier | Required | Unique ID of the project - usually given as a parameter of the Seed job
Project SCM type | Required | Type of SCM for the project. Must be unique for all branches of the project. As of now, only `git` and `svn` are supported.
Project SCM URL | Required | URL to the project SCM. For Subversion, this must be the URL to the project base, without `trunk` or branch path.
Project SCM credentials | None | If access to the project SCM needs authentication, the credentials must be provided here. See [SCM credentials](SCM credentials) for more details.
Type of trigger authorised | None | If the generated project must have pipeline events [triggered](Triggering) from SCM events, then the type of end point must be provided here. See [Triggering](Triggering) for more information.
Secret token for trigger authorisation | None | If triggering from SCM events must be secured, a token must be provided here. See [Triggering](Triggering) for more information.

## Pipeline configuration

Those parameters define some global aspects of the pipeline generations. They are usually fixed at Seed job level and define a whole class of generated projects.

Parameter | Default | Description
----------|---------|-------------
Project branch destructor | No | Check if a branch destructor job must be generated at the same level of the branch generator job. This job takes the branch name as a unique parameter and will destroy the branch folder.
Commit/revision parameter | |
Authorisations for the project | None | Authorisations to grant to the generated project folder. See the [authorisations documentation](Authorisations) for more information.
Extra Branch SCM parameter | No | Asks for an extra _Branch SCM_ parameter when generating a branch. See [Branch SCM path](Branch SCM path) for more information.
Extra branch parameters | None | Allows to define extra parameters when generating a branch. See [Extensions](Extensions) for more information.
Extra DSL for project generation | None | Allows to define extra steps to run when generating a project. See [Extensions](Extensions) for more information.
Extra DSL for pipeline generation | None | Allows to define extra steps to run when generating a branch. See [Extensions](Extensions) for more information.
Disable DSL scripts | No | By default, when generating a branch, both property files and Groovy DSL files are allowed to define a pipeline. Setting this flag will disallow a branch to be generated from a DSL script. This is useful when you want to enforce that a given class of projects can only be generated through pipeline descriptors based on property files. See [Generation](Generation) for more information.

## Naming strategy

A project is associated with a naming strategy which allows to compute the paths of the different items of a pipeline.

Parameter | Default | Description
----------|---------|-------------
Project folder path | `${project}` | Name of the project folder
Branch folder path | `${project}-${branch}` | Name of the branch folder _relative_ to the project folder
Project seed name | `${project}-seed` | Name of the job, in the project folder, which is used to generate branch folders
Project destructor name | `${project}-destructor` | Name of the job, in the project folder, which is used to remove branch folders (see also the _Project branch destructor_ parameter in the _Pipeline configuration_)
Branch seed name | `${project}-${branch}-seed` | Name of the job, in the branch folder, which generates or regenerates a branch pipeline
Branch start name | `${project}-${branch}-build` | Name of the job, in the branch folder, which starts the branch pipeline for a given commit
Branch name | `${branch}` | Expression which is used to translate the SCM branch name into a name useable for the creation of folders and jobs. Before this expression is evaluated, any defined branch prefix is removed (see below) and the name is normalised: any character other than `A-Za-z0-9._-` is replaced by a `-`
Ignored branch prefixes | None | When translating a SCM branch into a useable name (see just above), defines the list of prefixes to remove. In a SVN world, this will typically contain `branches/`

In all expressions, the following replacements are taken into account:

* `${PROJECT}` or `${BRANCH}` - name of the project or the branch in `UPPERCASE`
* `${PROJECT_}` or `${BRANCH_}` - name of the project or the branch in `UPPERCASE` and dashes (`-`) are replaced by underscores (`_`)
* `${project}` or `${branch}` - name of the project or the branch in `lowercase`
* `${Project}` or `${Branch}` - name of the project or the branch, capitalised
* any other unsupported replacement expression will be left as is

## Event strategy

## Project cached configuration

Once a project has been seeded - its folder and seed job have been created - its actual configuration is saved in Jenkins and will be retrieved from this cache for all subsequent operations:

* branch generation
* branch pipeline generation
* triggering

This allows the project configuration to be isolated from any change occurring in the origin seed job.

In order to realign the project with its seed, regenerate the project. Unless regenerated themselves, the
existing branches are not impacted.

## See also

* [Installation](Installation)
* [Generation](Generation)
* [Extensions](Extensions)
* [Authorisations](Authorisations)
* [Triggering](Triggering)

A _branch strategies loader_ is responsible to load a list of [branch strategies](Branch strategies) from the [global configuration](Configuration).

By default, only branch strategies based on [naming conventions](Branch strategies) are available, but it is possible to define completely custom branch strategies using the `BranchStrategy` extension point.

> Note that most naming strategies should be resolved using the [default configurable configurations](Branch strategies) and that you'll seldom need to develop your own branch strategy.

## Implementation

1. In your plug-in, define a class which implements the `BranchStrategy` or extends the `AbstractBranchStrategy` class (preferred method) and is defined as an `Extension`:

```java
@Extension
public class MyBranchStrategy extends AbstractBranchStrategy {
   ...
}
```

2. The `seed` plug-in will automatically register this branch strategy loader.

3. Your `BranchStrategy` must implement the following methods:

  * `String getId()` - Gets the unique ID for this strategy. This ID will be referred to by the Seed configuration file.
  * `SeedNamingStrategy getSeedNamingStrategy()` - gets the associated naming strategy (see below)
  * `void post(SeedEvent event, SeedLauncher seedLauncher, SeedConfiguration configuration, SeedProjectConfiguration projectConfiguration)` - resolving an event for this branching strategy, where:
    * `event` is the event to resolve
     * `seedLauncher` is your way to connect with the seed jobs
     * `configuration` is the global configuration
     * `projectConfiguration` is the specific project configuration

The returned `SeedNamingStrategy` is responsible for mapping project and branch ids to actual job paths. Refer to the [documentation](https://github.com/jenkinsci/seed-plugin/blob/master/seed-plugin/src/main/groovy/net/nemerosa/seed/config/SeedNamingStrategy.java) to know which methods must be implemented.

## Usage

Once your have a custom branching strategy, you can refer to it in your project or class configurations:

```yaml
classes:
   - id: custom-class
     branch-strategy: custom
```

where `custom` is the ID returned by your `BranchStrategy`.

## See also

* [Extensions](Extensions)
* [Branch strategies](Branch strategies)
* [Global configuration](Configuration)

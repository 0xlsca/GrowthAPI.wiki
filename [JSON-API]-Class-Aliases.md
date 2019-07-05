_Note: This feature is contained in an upcoming release and is **not** currently present in the published versions!_

# About

Class aliases are a nifty way to keep JSON definitions of growth-behavior clear of boilerplate definitions.

Because each definition has a Java-class as a target, the class has to be identified and retrieved by the backend API. Our computer might not have a problem if it needs to retrieve the class `net.minecraft.init.Blocks.WHEAT`, but for a programmer who needs to write a lot of these definitions, it can provide a hassle, especially with anonymous classes that cannot be identified unless the mod is compiled.

It also decouples the knowledge of a mod's inner workings (specifically the class names and locations) and helps API-users with keeping their focus on the definition of behavior.

For these reasons, the AliasManager has been introduced, which holds mappings between strings (aliases) and IGrowable instances.

Mod authors are encouraged to register their crops in the AliasManager of the currently present JSONParser.

_For future updates, an API-endpoint is planned which shall enable consumers to load alias mappings into the API without requiring the need to set up a mod and call the `AliasManager`._

## Registering aliases

For registering aliases, the methods `registerAlias(String, Class<? extends IGrowable>)` and `forceRegisterAlias(String, Class<? extends IGrowable>)` have been introduced in the `AliasManager` interface.
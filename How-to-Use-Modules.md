Modules must:

1. implement the `Module` interface
2. have a `ModuleProperty(name="...")` annotation that allows ICECP to identify their name
3. paths to module dependencies are added as manifest parameters (TODO document this, see `ModuleClassLoader` and `ModulesImpl`).

If you are looking to build a module from a template, you may consider using the [icecp-archetype](https://github.com/icecp/icecp-archetype).

### Build

See `module_sample` POM

### Running from Command Line

Once modules are compiled into a JAR file they can be run with:

```
[path to icecp-node]/target/appassembler/bin/icecp [path to module JAR]
```

Note that you will likely want to add the `-Dicecp.sandbox=disabled` property to the `$JAVA_OPTS` variable (`%JAVA_OPTS%` in Windows) to avoid the default restrictive permissions applied to the module's sandbox; for production, these permissions should be identified and only necessary ones granted (TODO document how to do this, see `PermissionManager`).

When a module is loaded, ICECP will look by default for a `config.json` file in the same directory as the JAR file. To specify the configuration in a different location to use for a module instance, use:

```
./icecp [path to module JAR]%[path to module JSON configuration]
```

If the configuration is not found, the module will still load but will not be able to access configuration data.

### Running programmatically

Within the ICECO application, modules are loaded and started in two separate steps using the `Modules` API. `Node` offers a helpful `loadAndStartModules()` method to do both but will load all modules present (identified by points 1 and 2 above) in the JAR at the passed URI. 

Using the `Modules` API, users with the correct permissions (see `ModulePermission`) can `load` and `start` modules separately and receive the started module instance IDs. This API also allows for loading a `Class` directly, not necessarily from a JAR file.

### Running within Eclipse

In Eclipse, you can create a Run Configuration to load ICECP and any modules. Open the Run Configurations dialog and create a new configuration (Run -> Run Configurations).  Select Java Application and the module as the project.  Set the main class to the ICECP main daemon (com.intel.icecp.main.MainDaemon).  See figure 1.

![Eclipse Config1](https://github.com/icecp/icecp/wiki/imgs/EclipseConfig1.jpg)
figure 1

Set the program arguments to the module jar file, and set any VM arguments needed to run the module.  See figure 2.

![Eclipse Config2](https://github.com/icecp/icecp/wiki/imgs/EclipseConfig2.jpg)
figure 2

Select the module project in Eclipse. Go to Project->Properties->Java Build Path. Add icecp-node as a Project in the Build Path.

### Running remotely

TODO document Commands API, JJS 

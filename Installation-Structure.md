A DEAP node has the following installation structure when installed using an RPM on a gateway; under `/home/deap/`:

```
/deap-node             # soft link to the latest version of deap-node below
/[deap-node version]   # deap-node install dir
/modules               # contains modules installed locally on this node
/rsd-init              # soft link to the latest version of rsd-main below
/[rsd-main version]    # main RSD-specific repository containing RSD unit files etc.
/deap-module-*         # A symlink for each module, pointing to latest installed module.
```

The `deap-node` installation will contain:

```
/bin             # scripts for running deap-node
/lib             # JAR dependencies for deap-node
/configuration   # configuration for core functionality
/permissions     # permission policies for allowed actions on the installed deap-node
```

The DEAP modules (contained within the `modules` directory above) have the following structure:

```
/[module name]                                    # the module install dir
/[module name]/[version]/[module name].jar        # the module JAR 
/[module name]/[version]/lib                      # (optional) JAR dependencies required for the module (excluding deap-node)
/[module name]/[version]/config.json              # (optional) a JSON configuration file for this module
```

Note: in some cases it may be preferable to deploy the modules packaged together with their dependencies, e.g. `[module name]-[version number]-jar-with-dependencies.jar`. In the future we should avoid this but initial deployments do this for convenience (e.g. RSD).

### Guidelines

For consistency across the platform, ensure that the module RPMs conform to the following guidelines:

 - running modules should be similar when running from an IDE or running on a deployed gateway; e.g. on a development machine, the module repository should contain a `config` directory so that when `target/[module name]-[version number].jar` is called, deap-node can find applicable configuration--no difference in logic
 - module RPMs should contain everything they need to run except the deap-node JAR
 - in the future, modules may be loaded over channels (not the command line) and the module `lib` folder would disappear into some sort of JAR cache
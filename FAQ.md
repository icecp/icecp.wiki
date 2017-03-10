Q1.	## What should the configuration looks like?
A1.     The configuration option passed to the run function of a module through a backed file is intended for basic configurability parameters only, not for configuring runtime parameters. Such parameters shall always be passed through a Channel that the run function subscribes to. Example like this:
```
    String configChannelName = moduleConfiguration.getOrDefault(node.getDefaultUri() + "/config”,   “config.channelName”);
    Channel<ConfigurationMessage>  configChannel = node.openChannel(new URI(configChannelName), 
ConfigurationMessage.class, Persistence.DEFAULT);
    configChannel.subscribe (new ConfigChannelHandler());
```
All config parameters should be held in a RuntimeConfigObject and the module should change functionality on any new config message.
2.	How module advertise what’s configurable (or non-configurable but only takes initial settings?)
3.	How the configuration is delivered to the corresponding module
4.	How the configuration is defined

We already have Configuration interface which implies that configuration is a flat of list key value pairs. 

The configuration option passed to the run function of a module through a backed file is intended for basic configurability parameters only, not for configuring runtime parameters. Such parameters shall always be passed through a Channel that the run function subscribes to. Example like this:

```
	String configChannelName = moduleConfiguration.getOrDefault(node.getDefaultUri() + "/config”, “config.channelName”);
Channel<ConfigurationMessage>  configChannel = node.openChannel(new URI(configChannelName), 
ConfigurationMessage.class, Persistence.DEFAULT);
configChannel.subscribe (new ConfigChannelHandler());
```

All config parameters should be held in a RuntimeConfigObject and the module should change functionality on any new config message.

However we might have to support a little more constringent requirement such as optional valid parameter value range for numerical (min, max), enumerated type (e.g. only takes on/off or 1/2/3, etc). String value type is already there.

RuntimeConfigObject and ConfigMessages will hold this type of information, hence no extension to the base configuration file option is needed. The motivation behind is that if a module is moved to another node, the runtime configuration must be forwarded to the new location and follow the instance. A file-bound config file would not permit this functionality.

We need a way for module to advertise what’s configurable, maybe a schema of some sorts so module author can say this is the list of parameters some are re-configurable, optionally having value range or only enumerated set. 
Yes, the plan was to use JSON schema and hold these parameters in the Digital Object Repository. The key to the DOR is an identifier and we plan to use the handle system. http://www.handle.net/ would be your starting point to read. We have experimented with the 8.0 beta version last year and it was very solid. The new 8.1 version is out any volunteers who want to download, install and test this version? Please let me know, I can help.

The schema of the schema needs to be defined by DEAP designer and infrastructure of the ways to advertise the schema is also implemented in DEAP so module author can just specify the schema in a text format and bundled with the module code.
Yes, we need to think about what this schema should contain – I will send information what I put into the Atlantic Ridge 3.0 Data-plane Architecture for Universal Digital Objects. 

We also have to expand the module interface to re-init the module, it’s up to the module to re-initialize itself or not or how, but we should provide the utility to check against the advertised schema before the actual reinitialization is allowed to happen.
This would be handled through the config channel.
 
Right now the configuration is delivered thru channel and I don’t see a need to use another messaging system such as D-bus. D-bus only solves the IPC on one node anyway and I don’t see us configure one node at a time in the near future like PMA. 
Correct, we do not need and want another mechanism in the core DEAP than what we have. Ideally, the exact use of the underlying protocol that we use (NDN, DDS, …) is described and easy to use through an SDK that we don’t need any additional functionality. However, if a module that we load has a non-native component (ie, an application, container, or virtual machine) we need to have that module stub interface directly with the non-native part. For example, the application inside the container wants to call “openChannel, subscribe, or publish.” For those calls, D-bus is currently my first choice for remote invocation of functionality inside the non-native module. Btw, DBUS is not tied to the same system (https://dbus.freedesktop.org/doc/dbus-tutorial.html#addresses) as it can use TCP and not just unix domain sockets.

So the scalability of configuration already require us to issue reconfig from one centralized location to multiple nodes and you already need a distributed way such as our current NDN based channels to do this.
I disagree, scalability does not require us to issue configuration from one centralized location. Reconfiguration could be the result from a collaborative effort of several nodes that “broadcast” – “y’all, reduce your network load, NOW!”

 Why bother to introduce another communication which only covers the last mile where we already have an end to end solution. So if we decide to use existing channels to push reconfig/reinit all we might as well code the client(node with one module) to push reconfig all way thru.
Exactly, configuration (static and dynamic) should come via channel. As I mentioned earlier, the configuration parameter for run is for basic / bootstrapping of systems.
 
If we have such configuration schema defined it is pretty easy to get that from each named module and create a GUI automatically based on the schema (integer, float, min, max or enumerations or string). Such client could be a command line tool.

Some other wild thoughts on life cycle management of a module in general:

Re-config is one of stages of the whole life cycle of a module, the whole life cycle of a module looks something like this:

Deploy->start with initial config->run->re-config->…->stop

Right now the deploy is handled thru RPM installation, start with initial config is thru commandline option of the node daemon, we are dealing with reconfig and we have infrastructure for stop
That is one way – to get people started. Similar to the simple config, loading modules from a local JAR is a means to get developers started and simple deployments off the ground. What we have also implemented is the distribution of modules via channels. The idea here is that in order to start a module, you send a “start <maven-module-coordinates>” to a module-management module (MMM) on a node. This MMM will now send a request to a module-server which will respond on a channel with the JAR of the requested module. The MMM will resolve dependencies and fetch all dependencies until the original module can be started. Since NDN provides in-network caching, it could already be the case that several JARs are already on the node and the local NDN-Forwarding-Daemon will return the JAR right away. Tim, we need to get this code polished to become part of our DEAP solution. 

Since NDN can provide message integrity through signing, each packet can be delivered from any location and still be verified to be the same that the original signer created. This allows to build very efficient and scalable content delivery networks. More to read here (http://schunter.org/blog/wp-content/uploads/2014/09/main.pdf) – if the names sound familiar – yes, Moreno was our intern working on security stuff for DEAP and Matthias is at the Intel ICRI in Darmstadt.

Maybe we should think about module as content published by channel after all isn’t that the goal of NDN? If we push module thru NDN, and we have a built-in module to handle module lifecycle then we have a deployment infrastructure to scale. 

So we could potential have the following two built-in modules (or combined into one) for our node daemon and nothing more:

Deploy/redeploy module (bootstrapping) which received any module deploy/update command from channel and deploy/update and start/restart the module
Reconfig module (could be bootstrapped by the first built-in module) to handle collection of configurability advertisement from modules and receive reconfig command from channels and re-init the target module.

If we could implement this then we could potentially implement a central control panel (node+control module) and do deployment of any other modules later. The initial RPM only contains node daemon and the initial bootstrap module and everything else can be deployed/reconfiged afterwards to save all other RPM. (SAFE challenge but we can deal with it somehow)

I think we have a very solid foundation to build stuff like these and kudo to Seb and Andrew for the initial architecture and design. Comments welcome. I will be Oregon April 14-15 for another F2F meeting but I can’t wait until then.

Thanks Wei for starting the discussion, these are excellent questions and we should track and keep them somewhere – anyone who wants to create a Q&A on our Wiki. Andrew, Tim and I will start spending time to answer these questions on a regular basis. We are looking forward to creative questions … let’s make this fun!


### Requirements

1. correct proxies (in the environment and in .gitconfig); reference your applicable proxy guidelines. 
2. Java 1.8+; [download](https://jdk8.java.net/download.html)
3. correct Maven 3+ setup; [download](https://maven.apache.org/download.cgi) and [configure](https://github.com/icecp/icecp/wiki/Setup-Maven)
4. _(optional)_ NDN as default channel implementation; [configure](https://github.com/icecp/icecp/wiki/Setup-NFD)
5. _(optional)_ SonarQube for code quality; [configure](https://github.com/icecp/icecp/wiki/Setup-SonarQube)

### Install

1. `git clone` this repository
2. In the cloned directory, run `mvn install`; if integration tests fail, add the `-DskipTests` option (remember: the code is under active development)
3. (optional) run `mvn package -Pas-application` to create the executable bundle under `target/appassembler`

### Run

 - from the command line execute `target/appassembler/bin/icecp`
 - from the IDE, configure the IDE to run `MainDaemon` with `-Dlog4j.configurationFile=configuration/log4j2.xml` and `-Djava.util.logging.config.file=configuration/logging.properties`
 - for loading modules see [How to Use Modules](https://github.com/icecp/icecp/wiki/How-to-Use-Modules)

Note: to see available command line options, add the `-h` or `--help` command line argument at the end.

### Debug

 - if executing from the command line, add `JAVA_OPTS=-Xdebug -agentlib:jdwp=transport=dt_socket,address=5000,server=y,suspend=y` to the environment and then debug from the IDE (e.g. [IntelliJ help](https://www.jetbrains.com/help/idea/2016.2/run-debug-configuration-remote.html), [Eclipse help](http://help.eclipse.org/neon/index.jsp?topic=%2Forg.eclipse.jdt.doc.user%2Ftasks%2Ftask-remotejava_launch_config.htm)).

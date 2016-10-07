When binding services' ports, you have the option to not specify a host port. Instead Docker will automatically choose 
a host port for you. In order to access this host port later on, you can reference them from the service definition:

```gradle
dcompose {
  database {
    image = 'mysql:latest'
    exposedPorts = ['3306'] // Optional, as already provided by image
    portBindings = ['3306']
  }
}

task runTestsAgainstDatabase(type: Test) {
  dependsOn 'startDatabaseContainer'
  
  doFirst {
    // The method findHostPort can only be called AFTER the container start task has executed. 
    // That's why it is wrapped in the doFirst block. This also has the advantage, that if the
    // dynamic port changes, it will not be influencing the test task's UP-TO-DATE check.
    systemProperty 'mysql.port', dcompose.database.findHostPort(3306)
    
    // For convenience:
    // If docker-host is using a linux socket, "localhost" will be assumed. Otherwise the hostname provided
    // via "tcp://hostname:port" will be parsed an returned.
    systemProperty 'mysql.host', dcompose.database.dockerHost
  }
  doLast {
    // For newer Gradle versions it is important to remove the "dynamic" system properties before
    // task execution ends as they will be persisted for future UP-TO-DATE checks.
    systemProperties.remove 'mysql.port'
    systemProperties.remove 'mysql.host'
  }
}
```
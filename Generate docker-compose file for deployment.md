For every subproject a task named `createComposeFile` will be created. This will create a 
compose file that can be used to deploy your app configuration:

```gradle
dcompose {
  database {
    baseDir = "..."
  }
  databaseTest {
    image = "..."
    deploy = false // Set to false to NOT include this service in the compose file.
  }
}
createComposeFile {
  target = file("$buildDir/docker-compose.yml") // default
    
  // If you need to modify the compose file before it is saved:
  beforeSave { config ->
    config.networks.default = [
      driver: 'overlay'
    ]
  }
}
```

All locally built services will first create an image and then include the image tag
instead of including the build definitions. This aims at providing "deployable" compose
files.

**Please note:** _As of now generating compose files is not supported for cross-project setups._
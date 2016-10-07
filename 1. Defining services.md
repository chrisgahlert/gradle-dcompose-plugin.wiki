This plugin is capable of either using an existing image or building a new one from a Dockerfile.
In order to control which method will be used in a service, you either need to set the `image`
property or the `baseDir` property. Setting both will result in an error.

# Use existing image

```gradle
dcompose {
  database {
    image = 'mysql' 
    
    command = ['sleep', '300'] // Optional, if provided by image
  }
}

test {
  dependsOn startDatabaseContainer
  finalizedBy removeDatabaseContainer
}
```

Executing `gradle test` will result in the following tasks being executed:

1. `:pullDatabaseImage`
1. `:createDefaultNetwork`
1. `:createDatabaseContainer`
1. `:startDatabaseContainer`
1. `:test`
1. `:stopDatabaseContainer`
1. `:removeDatabaseContainer`

# Build custom image from Dockerfile

```gradle
dcompose {
  myImage {
    baseDir = file('docker/')             // Required; will monitor directory for changes
    dockerFilename = 'Dockerfile'         // Optional
    repository = 'user/image'             // The name for the image repository (used for building and pushing)
    tag = 'myImage'                       // Optional
    memory = 1000000L                     // Optional
    memswap = 500000L                     // Optional
    cpushares = '...'                     // Optional
    cpusetcpus = '...'                    // Optional
    buildArgs = [arg1: 'val1', ...]       // Optional
    forceRemoveImage = true|false|null    // Optional
    noPruneParentImages = true|false|null // Optional
    buildNoCache = true|false|null        // Optional
    buildRemove = true|false|null         // Optional
    
    command = ['sh', '-c', 'echo abc']    // Optional, if provided by Dockerfile
  }
}

test {
  dependsOn startMyImageContainer
  finalizedBy removeMyImageImage
}
```

Executing `gradle test` will result in the following tasks being executed:

1. `:buildMyImageImage`
1. `:createDefaultNetwork`
1. `:createMyImageContainer`
1. `:startMyImageContainer`
1. `:test`
1. `:stopMyImageContainer`
1. `:removeMyImageContainer`
1. `:removeMyImageImage`
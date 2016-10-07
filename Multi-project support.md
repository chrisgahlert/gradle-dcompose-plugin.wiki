The default syntax for referencing services within a project is to reference them 
with their name like ```dcompose.myService```. In order to also support Multi-project 
setups, there is another syntax: ```dcompose.service(':project:myService')```. This
allows to reference a service from another project. _FYI: Although this looks like a 
Gradle task path it is actually referencing a service within that project.

Starting with version 0.5.0 all services in a subproject will automatically be connected
through the subproject's `default` network. In order to get inter-subproject communication
you need to connect the services to the same network.

```gradle
project(':prjA') {
  apply plugin: 'com.chrisgahlert.gradle-dcompose-plugin'
  
  dcompose {
    networks {
      backend
    }
    server {
      image = '...'
      exposedPorts = ['8080']
      volumes = ['/var/log']
      networks = [backend]
    }
  }
}

project(':prjB') {
  apply plugin: 'com.chrisgahlert.gradle-dcompose-plugin'
  
  dcompose {
    networks {
      frontend 
    }
    client {
      image = '...'
      links = [
        service(':prjA:server').link(),       // Container alias will default to 'server'
        service(':prjA:server').link('alias') // Or you can manually define an alias
      ]
      volumesFrom = [
        service(':prjA:server')
      ]
      networks = [ network(':prjA:backend'), frontend ] // If defined we don't need the links definition
    }
  }
  
  
  task copyFiles(type: DcomposeCopyFileFromContainerTask) {
    service = dcompose.service(':prjA:server')
    containerPath = '/some/dir/or/file'
  }
}
```

*Please note:* When using this plugin together with Gradle's _Configuration on Demand_, executing
a destructive task like _stop\*_ or _remove\*_ will trigger the evaluation of all projects.

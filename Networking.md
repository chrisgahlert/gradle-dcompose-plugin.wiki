Starting with version 0.5.0 all services within one subproject will be added to the same network.
Therefore linking services is not necessary anymore. You can now define compose like networks:

```gradle
dcompose {
  networks {
    frontend
    backend
    // default is always created and every container will be connected unless networks are defined
  }
  database {
    image = 'mongo:latest'
    networks = [backend]
    aliases = ['backup_database']
  }
  webserver {
    image = 'nginx:latest'
    env = ['PRIMARY_DB_HOST=database', 'SECONDARY_DB_HOST=backup_database']
    networks = [frontend, backend]
  }
  other {
    image = 'busybox:latest'
    networks << frontend
  }
  other2 {
    image = 'busybox:latest'
    networks = [frontend, backend, network('default')] // as 'default' is a reserved keyword you need to reference it by method
  }
```
In order to customize your services there are a number of different configuration options available.
They are all optional and can be applied like this:

```gradle
dcompose {
  myName {
    // image = '...' OR baseDir = file('...')
    
    <propertyName> = ... // See below
  }
}
```

# Build image properties

These properties apply to services which are built locally by setting the `baseDir` property.

| Property | Type | Description |
| --- | --- | --- |
| baseDir | File<br> *Default: null* | Defines the base dir where the docker build command will be called. Please note that when using a remote host this directory and all it's content will be transfered to the host. Thus you should use a subdirectory of your project containing only the relevant files. The content of the folder be be registered as the inputDir of the build task. <br><br> *Sample:* `file('build/docker/')`, `file('src/main/docker')`, `new File('/absolute/path')`
| dockerFilename | String<br> *Default: Dockerfile* | If you want to use a custom filename for the Dockerfile. <br><br> *Sample:* `'Dockerfile.server'`, `'otherFile'`
| memory | Long<br> *Default: null* | Set memory limit for build. <br><br> *Sample:* `1000000L` 
| memswap | Long<br> *Default: null* | Total memory (memory + swap), -1 to enable unlimited swap. <br><br> *Sample:* `500000L`
| cpushares | String<br> *Default: null* | CPU shares (relative weight).
| cpusetcpus | String<br> *Default: null* | CPUs in which to allow execution <br><br> *Sample:* `'0-3'`, `'0'`, `'1'`
| buildArgs | Map&lt;String, String&gt;<br> *Default: null* | Pass build-time variables. Users pass these values at build-time. Docker uses the buildargs as the environment context for command(s) run via the Dockerfile’s RUN instruction or for variable expansion in other Dockerfile instructions. This is not meant for passing secret values. <br><br> *Sample:* `[arg1: 'val1', 'arg-2': 'val2']`
| forceRemoveImage | Boolean<br> *Default: null* | Always remove intermediate containers.
| buildNoCache | Boolean<br> *Default: null* | Do not use the cache when building the image.
| buildRemove | Boolean<br> *Default: null* | Remove intermediate containers after a successful build (default behavior). (Default Docker behaviour if nothing defined.)
| forcePull | boolean<br> *Default: false* | Whether the build task should force pulling the parent image (defined in the Dockerfile's `FROM`) from the registry.

# Pull image properties

These properties apply to services which are pulled from a registry by setting the `image` property.

| Property | Type | Description |
| --- | --- | --- |
| image | String<br> *Default: null* | Sets the image to pull. If no tag is specified, *latest* is used by default. Whether the first part is a user repository or a private registry is determined by whether the first part contains a `.` or a `:`. <br><br> *Sample:* `'mysql'`, `'mysql:latest'`, `'mysql:1.2.3'`, `'user/mysql'`, `'user/mysql:latest'`, `'myregistry.com/mysql:1.2.3'`, `'localregistry:5000/mysql'`
| forcePull | boolean<br> *Default: false* | Whether the pull task should force pulling the image from the registry.

# Push image properties

These properties apply to both types of services and will be used when the publish image task is called.

| Property | Type | Description |
| --- | --- | --- |
| repository | String<br> *Build default: dcompose&lt;projectDirHash&gt;/&lt;serviceName&gt;* <br> *Pull default: &lt;image&gt;* | The repository name that will be used when building or publishing this image. This can be used to push a locally existing image (pulled or built) to a public/private registry. Whether the first part is a user repository or a private registry is determined by whether the first part contains a `.` or a `:`.<br><br> *Sample:* `'mysql'`, `'mysql:latest'`, `'mysql:1.2.3'`, `'user/mysql'`, `'user/mysql:latest'`, `'myregistry.com/mysql:1.2.3'`, `'localregistry:5000/mysql'` 
| deploy | boolean<br> *Default: true* | Whether this service should be included when creating a `docker-compose.yml` file by calling the `createComposeFile` task. Setting to false will disable pushing of this image as well.

# Remove image properties

| Property | Type | Description |
| --- | --- | --- |
| noPruneParentImages | Boolean<br> *Default: null* | Whether parent images should not be removed. (Docker default is false)

# Runtime container properties

The container properties are available for both types of services (existing image or custom 
built image). They apply, after the image has been pulled/built when the container is created.

| Property | Type | Description |
| --- | --- | --- |
| waitForCommand | boolean<br> *Default: false* | Whether the `start<Name>Container` task should wait until the container is not running anymore.
| waitTimeout | int<br> *Default: 0* | How long should we wait for the command to finish before failing. <br> &lt;=0 *Wait forever*<br> &gt;0 *Timeout in seconds*
| stopTimeout | int<br> *Default: 10* | How long should we wait for a container to stop gracefully (before killing it).
| ignoreExitCode | boolean<br> *Default: false* | Whether the exit code will be checked after running the container. (Only applies if `waitForCommand` is enabled.)
| preserveVolumes | boolean<br> *Default: false* | Whether the container's volumes should be preserved when removing/recreating the container. All volumes will be named in the format "`<dockerPrefix><containerName>__<PathToUpperCase>`".
| command | List&lt;String&gt; | A list of command parts that should be executed when starting the container.<br><br> *Samples:* <br>`['echo', 'hello']`<br>`['sh', '-c', 'echo $ENV']`<br>`'cmd'` will be converted to `['sh', '-c', 'cmd']`
| entrypoints | List&lt;String&gt; | A list of entrypoints.<br><br> *Sample:* `['/entrypoint.sh', ...]`
| env | List&lt;String&gt; | A list of environment variables passed into the container.<br><br> *Sample:* `['MY_VAR=test', 'OTHER=test2', ...]`
| workingDir | String | The container working dir the commands/entrypoints should start from.<br><br> *Sample:* `'/home'`
| user | String | The user which should be used to launch the command/entrypoints. <br><br> *Sample:* `'root'`
| readonlyRootfs | Boolean<br> *Default: null* | Whether the container's main filesystem should be readonly. If enabled, only volumes can be written to.
| volumes | List&lt;String&gt; | A list of volumes, which are provided by this container. These are additional to the volumes defined in the image or Dockerfile.<br><br> *Sample:* `['/data1', '/var/log', ...]`
| binds | List&lt;String&gt; | A list of volume bindings. Here you can specify which volumes or which host paths should be mounted in the container.<br><br> *Samples:* `['custom_volume:/data1', '/host/path:/var/log', 'vol:/tmp:rw', ...]`
| volumesFrom | List&lt;Container \| String&gt; | Here you can specify a list of other containers, whose volumes should be mounted. You can pass in the container instance by referencing it by value. If you specify a String, it will be interpreted as an external non-managed container. <br><br> *Sample:* `[database, 'non_managed_container', ...]`
| exposedPorts | List&lt;String&gt; | A list of ports or port ranges, that are available within this container.<br><br> *Sample:* `['8080', '10000-10020', ...]`
| portBindings | List&lt;String&gt; | A list of port bindings. These specify which host ports should be mapped to which container ports. The possible formats are `hostIp:hostPort:containerPort`, `hostIp::containerPort` and `containerPort`. If no host port has been given, a port will be automatically chosen. In order to find a dynamically chosen port, see chapter *Dynamic host ports*. <br><br> *Sample:* `['8080', '10000:8080', '1234-1236:1234-1236/tcp', '127.0.0.1::8080', '192.168.0.1:8080:8080']`
| publishAllPorts | Boolean<br> *Default: null* | Whether all ports of this container should be accessible from other containers.
| links | List&lt;ContainerDependency \| String&gt; | A list of containers, that this container should be linked to. You can create a `ContainerDependency` by calling a Container's `link` method - optionally with an alias. If you specify a String, it will be interpreted as an external non-managed container.<br><br> *Sample:* `[database.link(), database.link('otheralias'), 'non_managed_container', 'non_managed_container:alias',]` <br><br> As of version 0.5.0 linking containers is no longer necessary, as compose-like networks will be created.
| hostName | String | The hostname that should be given to the container instance. <br><br> *Sample:* `'myhost'`
| dns | List&lt;String&gt; | A list of DNS servers. <br><br> *Sample:* `['8.8.8.8', '8.8.4.4', ...]`
| dnsSearch | List&lt;String&gt; | A list of DNS search domains.<br><br> *Sample:* `['mydomain1', 'mydomain2', ...]`
| extraHosts | List&lt;String&gt; | A list of other hosts that will be made available through `/etc/hosts`. <br><br> *Sample:* `['hostname:1.2.3.4', ...]`
| networkMode | String | The network mode passed to Docker. <br><br> *Samples:* <br>`'bridge'`<br>`'none`<br>`'host`
| attachStdin | Boolean<br> *Default: null* | Whether the containers' stdin should be attached. If used in combination with `waitForCommand` it will redirect stdin to `System.in` by default.
| attachStdout | Boolean<br> *Default: null* | Whether the containers' stdout should be attached. If used in combination with `waitForCommand` it will redirect stdout to `System.out` by default.
| attachStderr | Boolean<br> *Default: null* | Whether the containers' stderr should be attached. If used in combination with `waitForCommand` it will redirect stderr to `System.err` by default.
| privileged | Boolean<br> *Default: null* | Whether this container should be started in privileged mode. This will give the container almost the same rights as the host itself. This is useful e.g. for running "Docker in Docker".
| networks | List&lt;String&gt;<br> *Default: \[ network('default') \]* | A list of networks that this container should be connected to. <br><br> *Sample:* `[ network('network1'), network(':otherproject:network2') ]`
| aliases | List&lt;String&gt; <br> *Default: null* | A list of aliases that can be used to reference a container on the same network. <br><br> *Sample:* `['alias1', 'alias2', ...]` <br><br> _The service name will automatically be added as well._
| dependsOn | List&lt;Service&gt; <br> *Defaut: null* | A list of services that this service depends on. These services will be created/started before this service and stopped/removed after this service. <br><br> *Sample:* `[myService1, service('myService2'), service(':project:myService3')`
| restart | String<br> *Default: null* | The container's restart policy.<br><br> *Sample:* `'on-failure'`, `'on-failure:10'`, `'always'` or `'unless-stopped'`

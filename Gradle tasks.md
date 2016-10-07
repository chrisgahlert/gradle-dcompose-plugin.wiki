# Container tasks
For each service definition the following tasks will be created:

| Task name | Depends on | Description |
| --- | --- | --- |
| `build<Name>Image` | - | Build an image based on the `Dockerfile` and `baseDir` definitions. <br><br> _Will be skipped, if the `baseDir` has not been set._ 
| `pull<Name>Image` | - | Pulls an image from the Docker hub. It will be skipped if an image with that name/id already exists. <br><br> _Will be skipped, if the `image` property has not been set._
| `push<Name>Image` | `build<Name>Image`, `pull<Name>Image` | Pushes the built/pushed image to the remote registry defined in the `repository` property. <br><br> _Will be skipped, if the `repository` property equals the `image` property or if `deploy` has been set to false._
| `create<Name>Container` | `build<Name>Image`, `pull<Name>Image` <br><br> for each network: `create<networkName>Network` | Creates or recreates a container based on the service definition. |
| `start<Name>Container` | `create<Name>Container` | Starts a previously created container. If the flag ```waitForCommand``` has been set to ```true``` this task will not complete until the container has stopped running. |
| `stop<Name>Container` | for each service, that contains this container in it's `links` or `dependsOn` definition: `stop<OtherContainer>Name` | Stops a container if it is running. It will be skipped otherwise.
| `remove<Name>Container` | `stop<Name>Container`<br><br> for each service, that contains this container in it's `volumesFrom`, `links` or `dependsOn` definition: `remove<OtherContainer>Name` | Removes a container. It will also remove the container's volumes if ```preserveVolumes``` has not been set to ```true``` |
| `remove<Name>Image` | `remove<Name>Container` | Removes the image locally. This will fail if a container, that is not managed by this plugin is still using this image.

# Network tasks
For each network the following tasks will be created:

| Task name | Depends on | Description |
| --- | --- | --- |
| `create<Name>Network` | - | Creates the bridge network.
| `remove<Name>Network` | for each container connected to this network: `remove<ServiceName>Container` | Removes the network.

# All tasks

Additionally, the following all-tasks will be created after applying the plugin (regaradless of whether service definitions were added or not):

* `buildImages`
* `pullImages`
* `createNetworks`
* `createContainers`
* `startContainers`
* `stopContainers`
* `removeContainers`
* `removeImages`
* `removeNetworks`
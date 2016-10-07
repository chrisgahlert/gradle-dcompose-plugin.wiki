In order to copy files from a running (or stopped) container, you can manually create a task to 
copy some files or directories from the container to the host:

```gradle
task copyFiles(type: DcomposeCopyFileFromContainerTask) {
  service = dcompose.database       // Just reference the service from which the files should be copied
  containerPath = '/some/dir/or/file'
  destinationDir = file(...)        // Default: "$buildDir/<taskName>/"
  cleanDestinationDir = true|false  // Default: false. Will remove the entire destination dir! Use with caution!
}
```
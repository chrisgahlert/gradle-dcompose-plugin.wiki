It is possible to redirect a container's stdin/stdout/stderr to custom streams:

```gradle
dcompose {
  cmdApp {
    image = 'ubuntu:latest'
    command = ['sh', '-c', 'echo `wc -w` words']
    waitForCommand = true // This is required
    attachStdout = true
    attachStderr = true
    attachStdin = true
  }
}

startCmdAppContainer {
  // Defining outputs is not necessary as "waitForCommand" causes this task to run always
  doFirst {
    stdIn = new ByteArrayInputStream("Hello world".bytes)    // default: System.in
    stdOut = new FileOutputStream(file("$buildDir/out.txt")) // default: System.out
    stdErr = new FileOutputStream(file("$buildDir/err.txt")) // default: System.err
  }
  doLast {
    stdOut.close()
    stdErr.close()
  }
}
```

*Please note:* _Docker for Mac (native) connected via a Unix socket currently doesn't support redirecting standard streams._
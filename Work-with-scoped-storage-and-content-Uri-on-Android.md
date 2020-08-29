In order to work with content Uris on Android you must use a file descriptor as following:

```
context.contentResolver.openFileDescriptor(contentUri, "r")?.let {
    container.open(FileInputStream(it.fileDescriptor).channel, IContainer.Type.READ, containerFormat)
}
```

```
context.contentResolver.openFileDescriptor(contentUri, "w")?.let {
    container.open(FileOutputStream(it.fileDescriptor).channel, IContainer.Type.WRITE, containerFormat)
}
```
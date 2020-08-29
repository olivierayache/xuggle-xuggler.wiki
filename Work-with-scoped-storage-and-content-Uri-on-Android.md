In order to work with content Uris on Android you must use a file descriptor as following:

```
context.contentResolver.openFileDescriptor(contentUri, "w")?.let {
    if (container.open(FileOutputStream(it.fileDescriptor).channel,
                        IContainer.Type.WRITE,
                        containerFormat) < 0) {
        throw ContainerException("Container fails to open")
    }
}
```
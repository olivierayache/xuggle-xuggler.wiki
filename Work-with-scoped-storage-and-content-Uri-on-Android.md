In order to work with content Uris on Android you can use [Xuggler Android Extensions](https://github.com/olivierayache/xuggle-xuggler-android)
```
container.open(contentUri.toString(), IContainer.Type.READ, containerFormat)

or 

container.open(contentUri.toString(), IContainer.Type.WRITE, containerFormat)
```

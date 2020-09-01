In order to work with content Uris on Android you can use [Xuggler Android Extensions](https://github.com/olivierayache/xuggle-xuggler-android) and use Content Uris as this:
```
container.open(contentUri.toString(), IContainer.Type.READ, containerFormat)

or 

container.open(contentUri.toString(), IContainer.Type.WRITE, containerFormat)
```

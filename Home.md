# Installing
TODO

## Example: Downloading, Resizing and Writing an image
```java
// Downloading and resizing an image
JMage.read("myURL").get().ifPresent(myImage -> myImage.resize(400, 400).write("myPath"))
```
What the example above is doing:

```java
Future<Optional<JImage>> future = JMage.read("myURL"); // Request connection
Optional<JImage> optional = future.get(); // Request download
if(optional.isPresent()) {
  JImage image = optional.get();
  image.resize(400, 400); // Resize the image to 400px by 400px
  image.write("myPath"); // write the image to a file (if no extension is provided, it will default to .png)
}
```

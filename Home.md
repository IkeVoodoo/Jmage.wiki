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

## Example: Converting an image to a circle
```java
JMage.read("https://i.imgur.com/552kzaW.png").get().ifPresent(mask -> JMage.read("myImageURL").get().ifPresent(image -> image.resize(width, height).mask(mask.resize(width, height)).write("myPath")))
```

What the example above is doing:

```java
Future<Optional<JImage>> future = JMage.read("https://i.imgur.com/552kzaW.png"); // Request connection
Optional<JImage> optional = future.get(); // Request download
if(optional.isPresent()) {
  JImage mask = optional.get();
  future = JMage.read("myImageUrl");
  optional = future.get();
  if(optional.isPresent()) {
    JImage image = optional.get();
    image.resize(width, height);
    mask.resize(width, height);
    image.mask(mask);
    image.write("myPath");
  }
}
```

## Example: Reading from a file
```java
// Works like the rest, however instead of an URL you pass a File
JMage.read(new File("yourPath"));
```

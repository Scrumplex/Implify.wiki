After you have successfully started your HTTP Server you can now create a HTTPHandle, so you have custom data and not just the default demo page.

## 1. Using a filesystem handler
If you just want to display files located in a folder you can use the preshipped `FileSystemHTTPHandler` by using the following code:
```java
// ImplifyServer implifyServer = ...;
// ...
File workingDir = new File("").getAbsoluteFile(); //Gets program's working dir
String[] indexFiles = {"index.html", "index.htm", "index.htm", "index.shtml"}; //Files used if the directory is accessed. Implify will search in the specified order.
implifyServer.setHttpHandler(new FileSystemHTTPHandler(workingDir, indexFiles);
// ...
// implifyServer.start();
```

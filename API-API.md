sometimes you need to override lib classes, that's what the Jarbooter class is for, it allows you to add URLs to the KnotClassLoader.

an example:
```java
LOGGER.info("Booting Jelly's DFU..."); // jelly-dfu is a compiled jar of her optimized DFU fork
JarBooter.addUrl(GrossFabricHacks.class.getResource("/test/jelly-dfu.jar"));
```
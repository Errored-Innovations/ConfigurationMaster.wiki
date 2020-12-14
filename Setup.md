As ConfigurationMaster is a utility rather than a functional plugin, developers must know how to utilise it within their plugins.

Contents

# Dependency Management
ConfigurationMaster can be used as a dependency in two different ways: as a separate plugin or a shaded dependency.

Requiring the plugin separately will mean that users will have to install the plugin in addition to yours. However, you are not required to carry out any extra steps to make your plugin work with ConfigurationMaster; in addition, as the plugin updates, you will have to keep up to date on updates as well. On the other hand, whilst shading a dependency can be messy, it does mean that users do not have to do any extra work and can install your plugin all in one piece - and you are able to keep up with CM updates at your own pace, although it is recommended to keep up to date in order to access new features and avoid bugs that may appear.

For managing your dependencies, you are recommended to use a framework such as Maven or Gradle. As of currently, this wiki will cover Maven, but when ready, it will also cover Gradle. If others want to suggest and explain other frameworks as well, they are free to open an issue requesting it.

<details>
  <summary>Maven Setup</summary>

As of currently, ConfigurationMaster uses Jitpack to host its jar file. To access it, add in the repository and dependency:

```xml
<repositories>
	<repository>
	    <id>jitpack.io</id>
	    <url>https://jitpack.io</url>
	</repository>
    </repositories>
    <dependencies>
        <dependency>
            <groupId>com.github.Thatsmusic99</groupId>
	    <artifactId>ConfigurationMaster</artifactId>
	    <version>v1.0-SNAPSHOT-7</version>
            <scope>provided</scope>
	</dependency>
    </dependencies>
```

If you are planning on shading the utility into your plugin, you need to remove the provided scope (since it tells Maven that the library will be present upon running and does not need shading).
</details>

# Initialisation
When you finally have the dependency set up, you're free to start using the API. 

To create a config file using CM, you can either extend it...
```java
public class MyConfigFile extends CMFile {

}
```
... or call it in the middle of whatever function you're calling.
```java
CMFile myConfigFile = new CMFile();
```
Because CMFile is abstract though, it will initialise a method called `loadDefaults`:
```java
CMFile myConfigFile = new CMFile() {
    @Override
    public void loadDefaults() {

    }
};
```
This is where the utility prefers you declare your default values. To try and keep the system as familiar as possible, you can add default values using the `addDefault` method, which also follows Bukkit's config system:
```java
CMFile myConfigFile = new CMFile() {
    @Override
    public void loadDefaults() {
        addDefault("foo", "bar");
    }
};
```
However, if you want to add comments, then there are two ways this can be done; either by using an alternative `addDefault` method or the `addComment` method:
```java 
CMFile myConfigFile = new CMFile() {
    @Override
    public void loadDefaults() {
        // Using addComment
        addComment("Hello, world!");
        addDefault("foo", "bar");
        // Using addDefault
        addDefault("test", "test1", "Testing 1, testing 2!");
    }
};
```
To later reload the config, just use the reload method:
```java
myConfigFile.reload();
```


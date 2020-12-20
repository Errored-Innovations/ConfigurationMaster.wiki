At the top of each configuration is the header, which is automatically generated to add some sort of introduction to the configuration. Here's how it looks in AdvancedTeleport, by me and Niestrat99:

![](https://i.gyazo.com/068efb2ad15206b01ab3960f7e83d02a.png)

It is compromised of the following:
- The plugin name at the very top, centered in the middle.
- The plugin authors right below it.
- The plugin description.
- External links to other useful sources that may be important to the plugin user.

Whilst it does a lot of the work itself, some plugin developers may want their own title or even none at all. In which case, these are the methods you want to know about.

As of currently, CM requires you to override the methods provided in order to customise their title. However, this will hopefully change in the future and you'll be able to change title properties through a setter.

<details>
<summary>Subclass</summary>

```java
public class MyConfigFile extends CMFile {
    
    @Override
    public void loadDefaults() {
        // ...
    }

    @Override 
    public String getTitle() {
        return "My Config Title";
    }
} 
```

</details>
<details>
<summary>In-Method Declaration</summary>

```java
CMFile myConfigFile = new CMFile() {
    @Override
    public void loadDefaults() {
        // ...
    }

    @Override
    public String getTitle() {
        return "My Config Title";
    }
}
```

</details>

### `getTitle`
**Return Type:** String  
**Description:** This is the title displayed at the very start of the header, often aligned in the center.

### `getSubtitle`
**Return Type:** String  
**Description:** The subtitle displayed after the title.

### `getDescription`
**Return Type:** String  
**Description:** The description of the plugin to be placed in the second section of the header. 

### `getExternalLinks`
**Return Type:** HashMap<String, String>  
**Description:** A list of external links - the key of the HashMap is the name of the link (e.g. Github, Wiki, Source, Discord) and the value is the link itself.
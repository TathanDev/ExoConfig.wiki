# Automatic Config Screen

ExoConfig automatically create a config screen for your mod's config !

## Screen Annotations

You can modify the config screen by using ScreenInfos annotations. These Annotations need to be put on the wanted field in your `ConfigClass`

- @ScreenInfos.NoDescription : Remove the description tooltip for this entry in the config screen
- @ScreenInfos.Hidden : Hide the entry in the config screen
- @ScreenInfos.InnerConfig: Set the field to an Inner config. This need to be applied to a Inner Class used as a field.

```java
@ConfigInfos(name = "test-config")
public class Config {

    @ScreenInfos.NoDescription
    public String name = "TestConfig";

    @ScreenInfos.Hidden
    public boolean secretEntry = true;
    
    @ScreenInfos.InnerConfig
    public InnerConfig innerConfig = new InnerConfig();
    
    public static class InnerConfig {
        
        public String innerValue = "Inner Value";
        public int innerNumber = 42;
    }
}
```
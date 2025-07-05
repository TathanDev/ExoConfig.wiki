# Create the config class

Your config class shouldn't have a constructor and need to be annotated with the @ConfigInfos annotation.

## @ConfigInfos

The @ConfigInfos need two parameters : the `name` of the config and the `side` of the config. The `side` will say the config will be synced or not. The default side is `COMMON`

*Config Exemple*

```java
@ConfigInfos(name = "test-config")
public class MyConfigClass {

    @ConfigInfos.PossibleStringValues({
            "TestConfig",
            "MyConfig",
            "CoolFig"
    })
    public String name = "TestConfig";

    @ConfigInfos.FileDescription("This is a test config file for ExoConfig.")
    public boolean enabled = true;

}
```

As you see in this exemple, some field two differents types of annotations. Let see @ConfigInfos annotations.


## Field Annotations

- `@ConfigInfos.FileDescription` : this annotation take a `string` and allow to set comment directly in `file.json` generated.

- `@ConfigInfos.PossibleStringValues` : this annotation take an array of `string` and set the possible values for a string field .

- `@ConfigInfos.PossibleIntValues` : this annotation take an array of `integer` and set the possible values for an integer field.

# Register your config

Now, you have a beautiful config class, but you need to use it.

Use the `ConfigsRegistry.getInstance().registerConfig()` to get the modified instance of your config.

The `registerConfig` takes two argument : a default instance of your config class and your config field.

*Registering exemple*

```java
public final class MyMod {

    public static MyConfigClass EXO_CONFIG;
    
    //Init class of your mod
    public static void init() {
        EXO_CONFIG = ConfigsRegistry.getInstance().registerConfig(new Config(), EXO_CONFIG);
    }
}
```

Now, you can use your config in your code !



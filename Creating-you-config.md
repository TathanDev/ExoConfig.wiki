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

# Custom Config Type

ExoConfig support almost every types of Java. But sometimes, some types can be serialize badly or problems may happen. That's why ExoConfig allow you to create custom Type with custom serializer, deserializer and post validation.

## Creating your Type

For this, you need to create a class that implements [`ConfigType<?>`](https://github.com/TathanDev/ExoConfig/blob/master/common/src/main/java/fr/tathan/exoconfig/common/types/ConfigType.java) with `?` being your type. This interface contains three methods :

- `serialize` : transform your type to a json element
- `deserialize` : transform a json element to your type
- `postValidation` : Handle post validation logic. For exemple, the [`RangedNumber`](https://github.com/TathanDev/ExoConfig/blob/master/common/src/main/java/fr/tathan/exoconfig/common/types/RangedNumber.java) throw an exception if the value is higher or lower than the minimums and maximums.

*Exemple*
You can find an exemple here : [RangedNumber.java](https://github.com/TathanDev/ExoConfig/blob/master/common/src/main/java/fr/tathan/exoconfig/common/types/RangedNumber.java)

## Registering your type

In your mod init method, use the `ConfigTypesRegistry#register` method. This method require your type class and a consumer that return an exemple of your type.

```java
public static void init() {

    ConfigTypesRegistry.register(RangedNumber.class, () -> new RangedNumber(0, 100, 50));

}
```


**Alternative**

You may want to register a custom behavior for an already existing class. This is possible. Use the `ConfigTypesRegistry#register` method that requires the class type and the serializer and deserializer.

```java
public class ResourceLocationType {

    public static JsonElement serialize(ResourceLocation src, Type typeOfSrc, JsonSerializationContext context) {
        return new JsonPrimitive(src.toString());
    }

    public static ResourceLocation deserialize(JsonElement json, Type typeOfT, JsonDeserializationContext context) {
        if (json.isJsonPrimitive()) {
            JsonPrimitive obj = json.getAsJsonPrimitive();
            return ResourceLocation.parse(obj.getAsString());

        }
        throw new IllegalArgumentException("Invalid JSON for ResourceLocation: " + json);
    }

}
```

and then register it :

```java
public static void init() {

    ConfigTypesRegistry.register(ResourceLocation.class, ResourceLocationType::serialize, ResourceLocationType::deserialize);
}
```
# Automatic Config Screen

ExoConfig automatically create a config screen for your mod's config !

## Screen Annotations

You can modify the config screen by using ScreenInfos annotations. These Annotations need to be put on the wanted field in your `ConfigClass`

- `@ScreenInfos.Hidden` : Hide the entry in the config screen
- `@ScreenInfos.InnerConfig` : Set the field to an Inner config. This need to be applied to a Inner Class used as a field.
- `@ScreenInfos.Description` : Set the description of a field. Require a string. This string will be the `translation` of the description if translatable is set to `true`. Otherwise, the field description will be the string passed.

```java
@ConfigInfos(name = "test-config")
public class Config {

    @ScreenInfos.Hidden
    public boolean secretEntry = true;
    
    @ScreenInfos.InnerConfig
    public InnerConfig innerConfig = new InnerConfig();
    
    @ScreenInfos.Description(value = "This is a test configuration file.", translate = false)
    public String name = "TestConfig";

    public static class InnerConfig {
        
        public String innerValue = "Inner Value";
        public int innerNumber = 42;
    }
}
```

## Screen Registering

ExoConfig handle config screen registering only on Neoforge *for the moment*.

### Neoforge Screen Registering

In your init method, use `PlatformHelper#registerConfigScreen`. This method takes two argument : your modid and your config field.

```java

public final class ExoConfig {

    public static final String MOD_ID = "exoconfig";
    public static MyConfigClass EXO_CONFIG;

    public static void init() {
        EXO_CONFIG = ConfigsRegistry.getInstance().registerConfig(new Config(), EXO_CONFIG);
        PlatformHelper.registerConfigScreen(MOD_ID, EXO_CONFIG);
    }
```

### Fabric Screen Registering

You can register your screen with differents mod, here I will use [https://modrinth.com/mod/modmenu/](ModMenu).
I suppose you have read the [https://github.com/TerraformersMC/ModMenu?tab=readme-ov-file#getting-started](`ModMenu Wiki`).

In your `ModMenuCompat` class that implements ModMenuApi, use the `ConfigScreen` class for your screen.

```java
public class ModMenuCompat implements ModMenuApi {
    
    public static Screen createModsScreen(Screen previous) {
        return new ConfigScreen<>(previous, ModMainClass.EXO_CONFIG);
    }

}
```

## Custom Entry Widget

Like I said, ExoConfig automatically creates your Config Screen and use pre-made widget for certains types likes `Int`, `Double`, `Float`, `String` or `Boolean`.

But you can easily add your own widget or replace pre-existing ones.

For that, you can use `ConfigWidgetRegistry.getInstance().registerComponent(Class<?> componentClass, Function<WidgetFactory, AbstractWidget> component)`to register your own widget for wanted class. This need to be call in your Client Init method.

*An exemple for registering a Widget for the Boolean.class*

```java 

public class ClientMainClass {

    public static void init() {
        registerWidgetEntry();
    }

    public static void registerWidgetEntry() {

        ConfigWidgetRegistry.getInstance().registerComponent(Boolean.class,
                (factory) -> {
                    StateButton button = new StateButton(0, 0, 150, 20, Component.literal("StateButton"), (boolean) factory.defaultValue(), (b) -> {
                        try {
                            factory.field().set(factory.configInstance(), b);
                        } catch (IllegalAccessException e) {}
                    });

                    if(ScreenUtils.showTooltip(factory.field())) button.setTooltip(Tooltip.create(factory.description()));
                    return button;
                }
        );

    }

}
```

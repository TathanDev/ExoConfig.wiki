# ExoConfig

Learn how to create your config using the wonderful ExoConfig !

- [Creating Your Config](https://github.com/TathanDev/ExoConfig/wiki/Creating-you-config)
- [Create Your Config Scren](https://github.com/TathanDev/ExoConfig/wiki/Config-Screen)


## Add the mod to your dev env

Maven Repository
```groovy
maven {
    name "exodusRepositoryReleases"
    url "https://maven.exodusstudio.org/releases"
}
```

Dependency
```groovy
modImplementation "fr.tathan.exoconfig:exoconfig-$loader-$minecraft-version:$exoconfig-version"
```

Of course, replace `$loader` by the loader (available : common, fabric, neoforge), $minecraft-version by the minecraft version and $exoconfig-version by the correct version.

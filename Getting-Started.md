Composed is a lightweight configuration file library for Minecraft. 
# Using in a Mod
To use it in your mod you need to first add it to gradle. First add this to your `build.gradle`.
```groovy
repositories {
    maven { url 'https://jitpack.io' }
}
```
Then add this line to your `dependancies`, replacing `VERSION` with the most recent version, found in either [releases](https://github.com/z3roco01/composed/releases) or the [README.md](https://github.com/z3roco01/composed/blob/master/README.md) or the [Modrinth page](https://modrinth.com/mod/composed)
```groovy
modApi ("com.github.z3roco01:composed:VERSION")
```
If you want the mod to be packaged with your mod you can replace that line with this:
```groovy
include modApi("com.github.z3roco01:composed:VERSION")
``` 
Next see [Making a Configuration Class](https://github.com/z3roco01/composed/wiki/Making-a-Configuration-Class) and [Loading/Storing a Configuration File](https://github.com/z3roco01/composed/wiki/Loading-Storing-a-configuration-file)
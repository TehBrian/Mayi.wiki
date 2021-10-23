### 1. get the dependency in your project
RestrictionHelper is published on Maven Central.

![Maven Central](https://img.shields.io/maven-central/v/xyz.tehbrian/restrictionhelper)

Replace `[latest version]` with the version found above.

```kotlin
repositories {
    mavenCentral()
}

dependencies {
    compile("xyz.tehbrian:restrictionhelper:[latest version]")
}
```

### 2. shade and relocate the dependency
Replace `[your plugin package]` with your plugin's package.

```kotlin
plugins {
    id("com.github.johnrengelman.shadow") version "7.0.0"
}

tasks.shadowJar {
    relocate("xyz.tehbrian.restrictionhelper", "[your plugin package].libs.restrictionhelper")
}
```
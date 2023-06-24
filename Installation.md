Starting with version 2.2.0, dependencies are published on maven central. Older versions (<2.2.0) are available on jitpack.io

**Versions >= 2.2.0**

```kotlin
dependencies {
    implementation "io.github.smiley4:ktor-swagger-ui:<VERSION>"
}
```

**Versions < 2.2.0**

1. Add the JitPack repository
```kotlin
repositories {
    maven { url = uri("https://jitpack.io") }
}
```

2. Add the dependency
```kotlin
dependencies {
    implementation "io.github.smiley4:ktor-swagger-ui:<VERSION>"
}
```

**Install the "SwaggerUI"-plugin**

```kotlin
install(SwaggerUI)
```
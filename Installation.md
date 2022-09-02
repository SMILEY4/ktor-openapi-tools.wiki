Step 1. Add the JitPack repository

```kotlin
repositories {
    maven { url "https://jitpack.io" }
}
```

Step 2. Add the dependency

```kotlin
dependencies {
    implementation 'io.github.smiley4:ktor-swagger-ui:<VERSION>'
}
```

Step 3. Install the "SwaggerUI"-plugin

```kotlin
install(SwaggerUI)
```
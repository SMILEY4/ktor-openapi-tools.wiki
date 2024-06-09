The default schema-generator and json-serializer may not support kotlinx or multiplatform. This example shows how to replace these with one compatible with kotlinx and multiplatform.

[jackson](https://github.com/FasterXML/jackson) and [victools/jsonschema-generator](https://github.com/victools/jsonschema-generator) will be replaced with [Kotlin.serialization](https://github.com/Kotlin/kotlinx.serialization) and [tillersystems/json-schema-serialization](https://github.com/tillersystems/json-schema-serialization).



## Replacing the Example Json-Serializer

Create a new Json-instance used for serializing. The same instance can also be used for schema-generation.

```kotlin
val json = Json {
    prettyPrint = true
    encodeDefaults = true
}
```

The default json-serializer is replaced with [Kotlin.serialization](https://github.com/Kotlin/kotlinx.serialization)

```kotlin
install(SwaggerUI) {
    encoding {
        exampleEncoder { type, value ->
            json.encodeToString(serializer(type!!), value)
	}
        //...
    }
}
```



## Replacing the Schema-Generator

Create a new Json-instance used for schema-generation. The same instance can also be used for json-serialization.

```kotlin
val json = Json {
    prettyPrint = true
    encodeDefaults = true
}
```

The default schema-generator is replaced with [tillersystems/json-schema-serialization](https://github.com/tillersystems/json-schema-serialization)

```kotlin
install(SwaggerUI) {
    encoding {
    	//...
        schemaEncoder { type ->
            json.encodeToSchema(serializer(type), generateDefinitions = false)
	}
        schemaDefinitionsField = "definitions"
    }
}
```


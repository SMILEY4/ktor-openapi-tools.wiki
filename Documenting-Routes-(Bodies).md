Adding information about request and response bodies.

```kotlin
get("hello", {
    request {
        body<String>() {
            // request body
        }
    }
    response {
        HttpStatusCode.OK to {
            body<String>() {
                // response body
            }
        }
    }
}) {
    // handle request...
}
```



## Basic Body-Specification

```kotlin
body<String>() {
    description = "A brief description of the request body"
    required = true
    example("First", /*value*/) {
        summary = "A short summary of the example"
        description = "A longer description of the example"
    }
    example("Second", /*value*/)
}

body { // body without a schema
    //...
}
```

- `description` - A brief description of the body
- `required` - whether the body is required or optional
- `example` - specifies a single example for the body. Any amount of examples can be added to a body. See below for more information.



## Schema of the Body 

Any primitive or more complex Kotlin-class can be used as the schema of a body. If no media-type is specified, a matching one will be picket automatically. The media type for primitive types is currently always `text/plain` and `application/json` for complex types. 

```kotlin
body<Int>()
body<Pet>()
body<List<Pet>>()

data class Pet(
    val id: Int,
    val name: String,
    val tag: String
)
```

Types can alternatively also be provided as a normal function-parameter, tough this method has some limitations, especially when it comes to generic-types.

```kotlin
body(Int::class)
body(Pet::class)
body(Array<Pet>::class)
```



## Custom Schemas

### Custom Predefined Schemas

Schemas can be pre-configured in the plugin-configuration and then referenced by an id.

```kotlin
install(SwaggerUI) {
	schemas {
    	json("myCustomJsonSchema") {
        	"""
            {
                "type": "object",
                "properties": { ... }
            }
        	""".trimIndent()
        }
        openApi("myCustomSchema") {
            Schema<Any>().apply { /*...*/ }
        }
        remote("myRemoteSchema", "http://localhost:8080/schemas/myschema.json")
    }
}
//...
body("myCustomJsonSchema")
body("myCustomSchema")
body("myRemoteSchema")
```

- **json** - provide the schema as a json-schema
- **openApi** - provide the schema as a "Schema"-Object
- **remote** - the schema can be found at the given url. Only the reference is added to the OpenApi-Spec, not the complete schema.

### Custom Schema-Builder

A custom builder for converting a `Type` to a json-schema can also be provided.

```kotlin
install(SwaggerUI) {
	schemas {
        jsonSchemaBuilder { type -> myJsonSchemaBuilder(type) }
    }
}
```

If  `null` is returned for a type, the default built-in json-schema-builder is used for this type instead.



## Media Types

A request/response body can have any amount of supported media types. If no media type is specified and a schema exists, a media type will automatically be chosen (usually "application/json" for complex models and arrays and "text/plain" for everything else)

```kotlin
body<Pet>() {
    mediaType(ContentType.Application.Json)
    mediaType(ContentType.Application.Xml)
}

body {
    mediaType(ContentType.Image.PNG)
    mediaType(ContentType.Image.JPEG)
    mediaType(ContentType.Image.SVG)
}
```



## Body Examples

Example objects can be provided with each body.

```kotlin
body<Pet>() {
    example("First", Pet(1, "Chloe", "cat")) {
        summary = "A short summary of the example"
        description = "A longer description of the example"
    }
    example("Second", Pet(2, "Oliver", "dog"))
}

body<List<Pet>>() {
    example("Example",  listOf(
        Pet(1, "Chloe", "cat"),
        Pet(2, "Oliver", "dog")
    ))
}

data class Pet(
    val id: Int,
    val name: String,
    val tag: String
)
```

```
example(name: String, value: Any) {
    ...
}
```

- `name` - each example must have a new
- `value` - the example value as a kotlin/java object
- `summary` - A short summary of the example
- `description` - A longer description of the example

Adding information about request and response bodies.

```kotlin
get("hello", {
    request {
        body(/*schema*/) {
            // request body
        }
    }
    response {
        HttpStatusCode.OK to {
            body(/*schema*/) {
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
body(/*schema*/) {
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

- `schema` - (optional) the schema of the body as a "KClass" (see below for more information)
- `required` - whether the body is required or optional
- `example` - specifies a single example for the body. Any amount of examples can be added to a body. See below for more information.



## Single Objects as bodies

```kotlin
body(Short::class)
body(UInt::class)
body(Boolean::class)
body(String::class)
body(Pet::class) {
    //...
}

data class Pet(
    val id: Int,
    val name: String,
    val tag: String
)
```

A Kotlin-class is given as the schema for the body. This can be either a primitive type as for example `Byte::class`, `Boolean::class` or `String::class` or any other more complex class, e.g. `Pet::class`.

The media type for primitive types is currently always `text/plain` and `application/json` for complex types. 

The json-schema for complex types is generated on the fly and provided via an automatically created route, (i.e. it is currently not part of the api-json). 



## Collections as bodies

```kotlin
body(IntArray::class)
body(Array<ULong>::class)
body(Array<String>::class)
body(Array<Pet>::class) {
    //...
}

data class Pet(
    val id: Int,
    val name: String,
    val tag: String
)
```

Just as with single objects, arrays of any type can be specified as the schema for a body. The media type for any array is currently `application/json`. 



## Media Types

A request/response body can have any amount of supported media types. If no media type is specified and a schema exists, a media type will automatically be chosen (usually "application/json" for complex models and arrays and "text/plain" for everything else)

```kotlin
body(Pet::class) {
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
body(Pet::class) {
    example("First", Pet(1, "Chloe", "cat")) {
        summary = "A short summary of the example"
        description = "A longer description of the example"
    }
    example("Second", Pet(2, "Oliver", "dog"))
}

body(Array<Pet>::class) {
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

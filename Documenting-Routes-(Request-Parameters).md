Adding information about path, query and header request parameters. See the official [OpenAPI Specification](https://swagger.io/specification/#parameter-object) for more information.

```kotlin
get("image/{name}", {
    request {
        pathParameter("name", String::class) {
            description = "The name of the image"
        }
        queryParameter("color", Color::class) {
            description = "The color of the image"
            required = false
            allowEmptyValue = false
            explode = false
            allowReserved = false
        }
        headerParameter("X-Color", String::class) {
            description = "The color of the image"
            deprecated = true
        }
    }
}) {
    // handle request...
}

enum class Color {
    RED, GREEN, BLUE
}
```

- `pathParameter` - adds information about a parameter provided in the url. The name should match a template path segment. A schema can be provided as a kotlin-class and specifies the data-type of the parameter (e.g. String, Int, any enum, collections via Array<...> or IntArray, ...)
- `queryParameter` - adds information about a query parameter
- `headerParameter` - adds information about a parameter provided in the http-header


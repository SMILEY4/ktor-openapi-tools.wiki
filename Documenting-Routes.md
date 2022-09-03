The Swagger-UI plugin provides functions to create get, put, post, delete, ... routes. These work exactly the same as their respective base Ktor-functions, but allow OpenAPI documentation to be added. Functions to create routes provided by the plugin and those from Ktor can be mixed and allow for a gradual enhancement of the api with documentation. 

```kotlin
routing {
    
    route("api") {
        
        get {
            // handle request...
        }
        
        get("hello", {
            // add api-documentation here...
        }) {
            // handle request...
        }
        
    }
    
}
```

- [Basics](Documenting-Routes-(Basics))
- [Request Parameters](Documenting-Routes-(Request-Parameters))
- [Responses](Documenting-Routes-(Responses))
- [Request and Response Bodies](Documenting-Routes-(Bodies))
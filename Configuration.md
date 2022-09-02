When installing the plugin with `install(SwaggerUI)`, sensible default values will be used and can be overwritten when required.

By default, the swagger-ui is available at "localhost:8080/swagger-ui" (assuming the application is running on localhost:8080).



## Swagger

Configuration of the Swagger-UI itself

```kotlin
install(SwaggerUI) {
    swagger {
        forwardRoot = false
        swaggerUrl = "swagger-ui"
    }
    //...
}
```

- `forwardRoot` - whether to forward the "/"-route to the swagger-ui
- `swaggerUrl` - the url at which the swagger-ui is available



## Info

Metadata about the API. See the official [OpenAPI Specification](https://swagger.io/specification/#info-object) for further information.

```kotlin
install(SwaggerUI) {
    info {
        title = "Api"
        version = "latest"
        description = "My Api"
        termsOfService = "http://example.com/terms"
        contact {
            name = "API Support"
            url = "http://www.example.com/support"
            email = "support@example.com"
        }
        license {
            name = "Apache 2.0"
            url = "https://www.apache.org/licenses/LICENSE-2.0.html"
        }
    }
    //...
}
```



## Server

Connectivity information to any amount of target servers. See the official [OpenAPI Specification](https://swagger.io/specification/#server-object) for further information.

```kotlin
install(SwaggerUI) {
    server {
        url = "localhost:8080"
        description = "Development server"
    }
    server {
        url = "https://example.com/"
        description = "Example server"
    }
    //...
}
```



## Security Scheme

The security mechanisms that can be used across the API. See the official [OpenAPI Specification](https://swagger.io/specification/#security-requirement-object) for further information.

```kotlin
install(SwaggerUI) {
    securityScheme("MyBasicAuth") {
        type = AuthType.HTTP
        scheme = AuthScheme.BASIC
    }
    securityScheme("MyJwtAuth") {
        type = AuthType.HTTP
        scheme = AuthScheme.BEARER
        bearerFormat = "jwt"
    }
    //...
}
```



## Others

Miscellaneous configuration

```kotlin
install(SwaggerUI) {
    defaultUnauthorizedResponse = {
        description = "Username or password invalid."
        // ...
    }
    defaultSecuritySchemeName = "MyBasicAuth"
    automaticTagGenerator = { url -> url.firstOrNull() }
    //...
}
```

- `defaultUnauthorizedResponse` - the response-information for a "401 Unauthorized"-response to automatically add to each protected route - if not specified otherwise. See [Responses](./Documenting-Routes-(Responses).md) for more information.
- `defaultSecuritySchemeName` - The name of the security scheme to automatically use for each protected route - if not specified otherwise.
- `automaticTagGenerator` - Takes the url of a route as a list (split at "/") and returns an OpenAPI-Tag or null for the route (null for "no tag").
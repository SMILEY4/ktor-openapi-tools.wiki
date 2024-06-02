Information about request and response bodies can be added in the respective blocks.

```kotlin
get("hello", {
    request {
        body<String>() {
            // document request body
        }
    }
    response {
        HttpStatusCode.OK to {
            body<String>() {
                // document response body for "OK"
            }
        }
        HttpStatusCode.NotFound to {
            body<String>() {
                // document response body for "Not Found"
            }
        }
    }
}) {
    // handle request...
}
```

**More Information:**
 - [Basics](V2-Request-and-Response-Bodies-Basics)
 - [Custom Schemas](V2-Request-and-Response-Bodies-Custom-Schemas)
 - [Examples](V2-Request-and-Response-Bodies-Examples)
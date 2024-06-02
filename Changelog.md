## 2.10.0

- [ktor.deployment.rootPath](https://ktor.io/docs/server-configuration-file.html#predefined-properties) is appended to paths in openapi.json

## 2.9.0

- added option to manually configure routing for swagger-ui and api-spec-json
- added (back) jackson-module - results in jackson annotation and sub-types being detected automatically again

## 2.8.0

- add hook whenBuildOpenApiSpecs to process/customize final api-content after openapi-generation generation
- add withCredentials (see https://swagger.io/docs/open-source-tools/swagger-ui/usage/configuration)

## 2.7.5

- bump victools/jsonschema-generator to 4.33+ and include Option.INLINE_NULLABLE_SCHEMAS

## 2.7.4

- fix bug: incorrect handling of rootHostPath

## 2.7.3

 - change name of AuthScheme#BEARER from "Bearer" to "bearer"
 - bump ktor version to 2.3.7
 - bump swagger-parser version to 2.1.19

## 2.7.2

- fix bug: invalid property "name" in security schemes

## 2.7.1

- fix: displayed routes using the resources-plugin contained parameters in the url

## 2.7.0

- upgraded dependency versions
- fixed: missing properties that start with 'is[A-Z]' https://github.com/SMILEY4/ktor-swagger-ui/issues/60

## 2.6.0

- allow for multiple openapi-specs and swagger-uis
- simpler request and response-body schema customization (oneOf, multipleOf, custom)

## 2.5.0

- add support for type-safe routes / resources-plugin

## 2.4.0

- add support for external documentation

## 2.3.1

- fix bug: schemas with wildcard generics (e.g. Array<*>) throw exception

## 2.3.0

- add `rootHostPath` to plugin-config for improved support for reverse-proxies
- add `customSchemas.includeAll` to plugin-config to also include custom schemas that are not directly references by any route
- add github actions to automatically run tests and-code style-checks

## 2.2.3

- fix bug: schema for file-uploads not generated correctly

## 2.2.2

- fix bug: Schema-annotation with "nullable = true" breaks schema generation

## 2.2.1

- fixed a bug where the component name of schemas of inner array elements was wrong

## 2.2.0

- publish to maven central

## 2.1.0

- add flag `protected` to route-documentation to overwrite default behaviour, i.e. manually mark route as protected or not

## 2.0.0

- improved automatic schema handling
- changes in plugin-configuration
  - removed `canonicalNameObjectRefs`, `schemasInComponentSection`, `examplesInComponentSection`, `jsonSchemaBuilder`
  - replaced `automaticTagGenerator` with `generateTags`
  - added `encoding`-section
- schema and example generation process more extendable (via `encoding`-config section) allowing for simpler integration of other schema-generators  and json-serializers (e.g. supporting kotlinx and multiplatform) - see [KotlinxExample.kt](https://github.com/SMILEY4/ktor-swagger-ui/blob/develop/src/test/kotlin/io/github/smiley4/ktorswaggerui/examples/KotlinxExample.kt)
- print exceptions thrown during api generation

## 1.6.1

- upgrade swagger parser to 2.1.13 due to vulnerabilities

## 1.6.0

- add `@Example`-Annotation to add example values directly on fields of the model
- support for (some features of) the openapi-core `@Schema`-Annotation

## 1.5.0

- added "hidden"-flag to not include routes in openapi-spec

## 1.4.0

- add (basic) support for swagger @Schema-annotation to add more  information (mainly description, title, required, nullable) to  schemas/fields

## 1.3.2

- fix bug: primitive body types (int, float, ...) default to type "string" when specified via generics

## 1.3.1

- fix bug: example values for parameters could not be set and were mixed up with the "explode"-option

## 1.3.0

- allow multiple security schemes per route

## 1.2.0

- add config (`ignoredRouteSelectors`) to ignore specific ktor route-selectors
- enable usage of custom object schemas as object or array
- add option to mark routes as deprecated
- bugfix: changed `canonicalNameObjectRefs` in plugin-config from val to var

## 1.1.1

- fix bug: changed canonicalNameObjectRefs to var in plugin-config

## 1.1.0

- use simpleName instead of canonicalName for objects by default, can be configured via `canonicalNameObjectRefs`
- upgrade to ktor 2.2.2
- bugfix: fixed "operationsSorter"-value

## 1.0.2

- fix bug: json-schemas for maps were not generated correctly

## 1.0.1

- exclude documented-route from route-string

## 1.0.0

🥳

## 0.9.0

- make json-schema-generator configurable
- upgrade to ktor 2.2.1

## 0.8.0

- add (basic) support for multipart-bodies

## 0.7.0

- add additional configuration-options for swagger-ui
- fix: add missing enum mapping for schemas

## 0.6.0

- added support for custom predefined schemas
- added support for custom json-schema-builders

## 0.5.2

- fixed bug: configured rootPath (in application.conf) not respected

## 0.5.1

- fixed bug: security scheme not added to openapi-spec

## 0.5.0

- add `@DslMarker` for more safety
- protect Swagger-UI and OpenApi-json with custom authentication
- improved/proper support for generics in schemas (e.g. `body<MyResponse>()` as alternative to `body(MyResponse::class)`)
- support external json-schemas for bodies
- support for default responses and responses for custom status-codes
- support `operationId`


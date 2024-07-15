The default schema generator can be replaced and completly customized in the schema-section of the plugin config.

```kotlin
schemas {
    generator = { type ->
        // return a `io.github.smiley4.schemakenerator.swagger.data.CompiledSwaggerSchema`
        // for the given type here
    }
}
```

Schemas are automatically generated from types using [schema-kenerator](https://github.com/SMILEY4/schema-kenerator).

```kotlin
schemas {
    schemas {
        generator = { type ->
            type
                .processReflection()
                .generateSwaggerSchema()
                .withAutoTitle(TitleType.SIMPLE)
                .compileReferencingRoot()
        }
    }
}
```

More information can be found in the [wiki of the schema-kenerator project](https://github.com/SMILEY4/schema-kenerator/wiki) together with an overview of the additionaly required dependencies [here](https://github.com/SMILEY4/schema-kenerator/wiki/Modules-Overview).
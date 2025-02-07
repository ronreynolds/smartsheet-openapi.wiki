this project uses gradle to build and the `org.openapi.generator` plugin to convert the OpenAPI spec into Java code.
currently we're building Java-11 byte-codes because that seems a reasonable target (good functionality and not too cutting-edge).  at some point we'll probably want to try out Java-17 (or even 21 i suppose) but for now 11 seems reasonable.
note also this build doesn't use the generated build files for the API code but instead contains the dependencies copied from the generated code's gradle build.  this was just a simplification choice and might need to be revisited when/if time allows.  (the generated code is also being dropped into a `com.ronreynolds` package which obviously has to be changed if/when this library is officially adopted by Smartsheet). :crossed_fingers: 

# OpenAPI code-gen
* https://github.com/OpenAPITools/openapi-generator

## Gradle plugin task and configuration
* https://github.com/OpenAPITools/openapi-generator/blob/master/modules/openapi-generator-gradle-plugin/README.adoc
* [some generator-specific config options](https://openapi-generator.tech/docs/generators/java/)
  * the source-code contains some configuration missing from the above docs last time i checked (hint, hint)
  * https://github.com/OpenAPITools/openapi-generator/blob/master/modules/openapi-generator/src/main/java/org/openapitools/codegen/languages/AbstractJavaCodegen.java

```
val buildDirectory = layout.buildDirectory.get()
val openapiSource  = "$rootDir/src/main/resources/smartsheet-v2-openapi-v3.0.3.json"

openApiGenerate {
    inputSpec.set(openapiSource)
    outputDir.set("$buildDirectory/generated/api")

    generatorName.set("java")   // language for client (duh)
    library.set("native")   // the HTTP client lib; see java-generator docs for full list
    // packages to generate
    invokerPackage.set("com.ronreynolds.smartsheet")
    apiPackage.set("com.ronreynolds.smartsheet.api")
    modelPackage.set("com.ronreynolds.smartsheet.model")

    configOptions.set(mutableMapOf(
        "openApiNullable"                   to "false", // OpenAPI Jackson Nullable library (not needed?)
        "hideGenerationTimestamp"           to "true",  // seems kinda pointless
        "generateBuilders"                  to "true",
    ))
}
```
still working thru some of the config flags.  for instance we probably want to test out generation of a Spring-based library (as that would seem a common way to use the API).
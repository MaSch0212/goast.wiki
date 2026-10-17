The `KotlinOkHttp3ClientsGenerator` class is available in the [`@goast/kotlin`](https://www.npmjs.com/package/@goast/kotlin) NPM package.

## Purpose

The `KotlinOkHttp3ClientsGenerator` writes client code that calls an OpenAPI-described API: one client class per service, with a method for each operation that takes typed parameters and returns the model type of the response. The methods execute their requests with OkHttp and block until the response arrives, and the generator also writes the shared infrastructure the clients need, such as the request and error types and the object mapper. This is client-side code, the counterpart of the [Kotlin Spring Controllers Generator](Kotlin%20Spring%20Controllers%20Generator), which writes the server side. It reads the request and response types from the output of the [Kotlin Models Generator](Kotlin%20Models%20Generator), so that generator has to run first. Choose this generator for a plain, blocking client built on OkHttp, and use the [Kotlin Spring Reactive Web Clients Generator](Kotlin%20Spring%20Reactive%20Web%20Clients%20Generator) instead when your code runs on Spring WebFlux and needs non-blocking calls.

## Input

The `KotlinOkHttp3ClientsGenerator` requires the following input data:
- `kotlin.models`: The output of the [Kotlin Models Generator](Kotlin%20Models%20Generator). The client generator reads the Kotlin type of each request body, parameter and response schema from it, so the models generator must run first.

Services are taken from the parsed API data, and one client is generated per service. Services named `exclude-from-generation` are removed from the service list before generation starts.

## Configuration

### Common generator configuration

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| outputDir | `string` | `'generated'` | The directory where the generated files should be saved. Client files and the infrastructure files are placed in package-based subdirectories of it (see Output). |
| clearOutputDir | `boolean` | `true` | Whether to empty the output directory before generation starts. This happens once for the whole run, before any generator writes, so it also removes files that other generators or earlier runs left in `outputDir`. |
| existingFileBehavior | `'override' \| 'skip' \| 'error' \| 'count'` | `'error'` | What to do when a file already exists at its path. This applies to the client files and to the infrastructure files, including `Serializer.kt`. `'override'` overwrites it, `'skip'` leaves it untouched, `'error'` throws an error, and `'count'` writes the file to a `_1`-suffixed file name instead. |
| indent | `IndentOptions` | `{ type: 'spaces', count: 4 }` | The type of indentation to use. This Kotlin default replaces the core default of 2 spaces. Kotlin defaults are merged over the top-level generator configuration, so set `indent` in this generator's own configuration to change it. |
| newLine | `string` | `os.EOL` | The string to use for new lines in the generated files. |

### Common Kotlin generator configuration

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| typeNameCasing | `StringCasing \| StringCasingWithOptions` | `'pascal'` | The casing to use for type names. Here it is applied to the service name to build the client class name (`{Service}ApiClient`), which also determines the client file name. |
| parameterNameCasing | `StringCasing \| StringCasingWithOptions` | `'camel'` | The casing to use for parameter names. Applies to the parameters of the client methods and their request config helpers, including the request body parameter. |
| functionNameCasing | `StringCasing \| StringCasingWithOptions` | `'camel'` | The casing to use for function names. Applies to the client methods and to the `...WithHttpInfo` and `...RequestConfig` helpers. The `...RequestConfig` helper is declared with this casing but called with `'camel'`, so keep the default `'camel'`. |
| propertyNameCasing | `StringCasing \| StringCasingWithOptions` | `'camel'` | No effect on this generator. |
| enumValueNameCasing | `StringCasing \| StringCasingWithOptions` | `'snake'` | The casing to use for enum constant names. This generator does not declare enums. It uses this casing for the constants that parameter default values reference, so it must match the value used by the [Kotlin Models Generator](Kotlin%20Models%20Generator) that declared the enum. With the default, the value `available` becomes `AVAILABLE`. |
| constantNameCasing | `StringCasing \| StringCasingWithOptions` | `'snake'` | No effect on this generator. |
| globalImports | `string[]` | `'kotlin.*'`, `'kotlin.annotation.*'`, `'kotlin.collections.*'`, `'kotlin.comparisons.*'`, `'kotlin.io.*'`, `'kotlin.ranges.*'`, `'kotlin.sequences.*'`, `'kotlin.text.*'`, `'java.lang.*'`, `'kotlin.jvm.*'` | Imports that are not written to the generated files. Entries ending in `.*` exclude a whole package, other entries exclude one fully qualified type. **Note:** changing this currently has no effect. `KotlinFileBuilder` builds its `ImportCollection` without options, so only the default list above is applied. |
| includeSourceInDocs | `boolean` | `false` | Whether to include the source OpenAPI document path in the documentation comments of the generated client methods. |
| springBootVersion | `3 \| 4` | `3` | The targeted Spring Boot major version. Here it selects the Jackson packages. `3` uses `com.fasterxml.jackson.*` (Jackson 2). `4` uses `tools.jackson.*` (Jackson 3) for everything except annotations, which stay on `com.fasterxml.jackson.annotation`. It also changes the generated `Serializer` and the imports of the copied infrastructure files (see Output). |

### `KotlinOkHttp3ClientsGenerator` configuration

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| packageName | `string` | `'com.openapi.generated'` | The base package name for the generated clients and the infrastructure package. |
| packageSuffix | `string \| ((service?: ApiService) => string)` | `'.api.client'` | The suffix appended to `packageName` (include the leading `.`). Can also be a function that receives the service and returns the suffix for it. When the infrastructure package name is computed, the function is called without a service. |
| infrastructurePackageName | `string \| { mode: 'append-package-name' \| 'append-full-package-name' \| 'replace'; value: string }` | `{ mode: 'append-full-package-name', value: '.infrastructure' }` | The package of the infrastructure files. A string is used as it is. `'append-package-name'` appends `value` to `packageName`, `'append-full-package-name'` appends `value` to `packageName` plus `packageSuffix`, and `'replace'` uses `value` as it is. |
| basePath | `string \| RegExp \| ((basePath: string, service: ApiService) => string)` | Not set | The fallback of the `defaultBasePath` companion property, which the `basePath` constructor parameter defaults to. If not set, it is the URL of the first server in the service's document, or `'/'`. A string replaces the value. A `RegExp` keeps only the text it matches, or leaves the value unchanged if nothing matches. |
| pathModifier | `RegExp \| ((path: string, endpoint: ApiEndpoint) => string)` | Not set | Modifies the path of each endpoint before its path parameters are interpolated. A `RegExp` keeps only the text it matches, or leaves the path unchanged if nothing matches. |
| serializerJsonInclude | `'always' \| 'non-null' \| 'non-absent' \| 'non-default' \| 'non-empty' \| 'use-defaults'` | `'non-absent'` | The `JsonInclude.Include` value that the default `Serializer` uses for its property inclusion. It has no effect when `serializer` is `'parameter'`, because no `Serializer` is generated then. |
| serializer | `'static' \| 'parameter' \| { mode: 'static'; factory: AppendValue<KotlinFileBuilder> }` | `'static'` | Determines how the object mapper is provided to the clients.<ul><li>**`'static'`**: A `Serializer` object is generated in the infrastructure package and used by all clients as the default of the `objectMapper` parameter.</li><li>**`'parameter'`**: No `Serializer` is generated. The `objectMapper` is a required constructor parameter of each client and of `ApiClient`.</li><li>**`{ mode: 'static', factory }`**: Like `'static'`, but `factory` replaces the expression inside the `run { }` block that initializes `Serializer.jacksonObjectMapper`.</li></ul> |

## Output

The `KotlinOkHttp3ClientsGenerator` generates the following Kotlin files:
- One client file for each service, placed at `{outputDir}/{packagePath}/{TypeName}.kt`. `{packagePath}` is the client package (`packageName` followed by `packageSuffix`) with `.` replaced by `/`, and `{TypeName}` is the service name in `typeNameCasing` followed by `ApiClient`. With the default configuration, the service `Pets` produces `{outputDir}/com/openapi/generated/api/client/PetsApiClient.kt`.
- The infrastructure files, placed at `{outputDir}/{infrastructurePath}/`, where `{infrastructurePath}` is the infrastructure package with `.` replaced by `/`:
    - `ApiAbstractions.kt`, `ApiClient.kt`, `ApiResponse.kt`, `Errors.kt`, `PartConfig.kt`, `RequestConfig.kt`, `RequestMethod.kt` and `ResponseExtensions.kt`. These are copied from the bundled assets (`packages/kotlin/assets/client/okhttp3`) with the package name filled in. They are written on every run, even when there are no services.
    - `Serializer.kt`, if `serializer` is `'static'` or `{ mode: 'static' }`.
- No index file is generated.

With `springBootVersion: 4`, the copied assets import `tools.jackson.core`, `tools.jackson.databind`, `tools.jackson.module`, `tools.jackson.datatype` and `tools.jackson.dataformat` types instead of their `com.fasterxml.jackson` counterparts, and `Serializer.kt` uses `jacksonMapperBuilder()` with `DateTimeFeature` instead of `jacksonObjectMapper()` with `SerializationFeature`.

Example of generated output for the `Pets` service with the default configuration (abridged):

```kotlin
package com.openapi.generated.api.client

import com.fasterxml.jackson.databind.ObjectMapper
import com.openapi.generated.api.client.infrastructure.ApiClient
import com.openapi.generated.api.client.infrastructure.ApiResponse
// ...
import com.openapi.generated.api.client.infrastructure.Serializer
import com.openapi.generated.model.Pet
import okhttp3.Call.Factory
import okhttp3.HttpUrl
import java.io.File
import java.io.IOException

class PetsApiClient(
    basePath: String = defaultBasePath,
    client: Factory = defaultClient,
    objectMapper: ObjectMapper = Serializer.jacksonObjectMapper
) : ApiClient(basePath, client, objectMapper) {
    companion object {
        @JvmStatic
        val defaultBasePath: String by lazy {
            System.getProperties().getProperty(ApiClient.baseUrlKey, "/")
        }
    }

    /**
     * @throws IllegalStateException If the request is not correctly configured
     * @throws IOException Rethrows the OkHttp execute method exception
     * @throws UnsupportedOperationException If the API returns an informational or redirection response
     * @throws ClientException If the API returns a client error response
     * @throws ServerException If the API returns a server error response
     */
    @Throws(
        IllegalStateException::class,
        IOException::class,
        UnsupportedOperationException::class,
        ClientException::class,
        ServerException::class
    )
    fun getPet(id: String): Pet {
        val localVarResponse = getPetWithHttpInfo(id)

        return when (localVarResponse.responseType) {
            ResponseType.Success -> (localVarResponse as Success<*>).data as Pet
            // ...
        }
    }

    // ...
}
```

It also provides the following data that can be used by subsequent generators:
- `kotlin.clients`: A record that maps the service id (`ApiService['id']`) to the following information about the generated client:
    - `typeName`: The name of the client class.
    - `packageName`: The package of the client class. It is optional in the type, but the default generator always sets it.

No file path or infrastructure data is published.

## Extensibility

To extend the functionality of the `KotlinOkHttp3ClientsGenerator`, you have two options:

1. Create a class that extends the `DefaultKotlinOkHttp3Generator` class and override its protected methods, such as `getClientClass`, `getEndpointClientMethod`, `getParameterType` or `getRequestBodyType`.
2. Create a class that implements the `KotlinOkHttp3Generator` interface. Its `generate` method receives a `KotlinOkHttp3ClientGeneratorContext`, which includes the `service` to generate a client for, and returns a `KotlinOkHttp3ClientGeneratorOutput` (a `typeName` and an optional `packageName`).

You can use the custom implementation in two ways:

1. Initialize an instance of the `KotlinOkHttp3ClientsGenerator` with the custom class directly.
2. Create a new class that extends the `KotlinOkHttp3ClientsGenerator` and pass the custom implementation to its constructor.

These approaches allow you to customize and enhance the behavior of the `KotlinOkHttp3ClientsGenerator` to meet your specific requirements.

### Examples

#### Create a custom generator by extending the `DefaultKotlinOkHttp3Generator` class
```typescript
import { DefaultKotlinOkHttp3Generator } from '@goast/kotlin';

class CustomKotlinOkHttp3Generator extends DefaultKotlinOkHttp3Generator {
  // Implement custom methods and method overrides here
}
```

#### Create a custom generator by implementing the `KotlinOkHttp3Generator` interface
```typescript
import {
  KotlinOkHttp3ClientGeneratorContext,
  KotlinOkHttp3ClientGeneratorOutput,
  KotlinOkHttp3Generator
} from '@goast/kotlin';

class CustomKotlinOkHttp3Generator implements KotlinOkHttp3Generator {
  public generate(ctx: KotlinOkHttp3ClientGeneratorContext): KotlinOkHttp3ClientGeneratorOutput {
    // Implement custom generation logic here
  }
}
```

#### Use the custom generator directly
```typescript
import { Factory, OpenApiGenerator } from '@goast/core';
import { KotlinModelsGenerator, KotlinOkHttp3ClientsGenerator } from '@goast/kotlin';

new OpenApiGenerator({ outputDir: 'out' })
  .useType(KotlinModelsGenerator)
  .useValue(new KotlinOkHttp3ClientsGenerator(Factory.fromType(CustomKotlinOkHttp3Generator)))
  .parseAndGenerateFromDir('.openapi');
```

#### Use the custom generator by extending the `KotlinOkHttp3ClientsGenerator` class
```typescript
import { Factory, OpenApiGenerator } from '@goast/core';
import { KotlinModelsGenerator, KotlinOkHttp3ClientsGenerator } from '@goast/kotlin';

class CustomKotlinOkHttp3ClientsGenerator extends KotlinOkHttp3ClientsGenerator {
  constructor() {
    super(Factory.fromType(CustomKotlinOkHttp3Generator));
  }

  // Implement custom methods and method overrides here
}

new OpenApiGenerator({ outputDir: 'out' })
  .useType(KotlinModelsGenerator)
  .useType(CustomKotlinOkHttp3ClientsGenerator)
  .parseAndGenerateFromDir('.openapi');
```

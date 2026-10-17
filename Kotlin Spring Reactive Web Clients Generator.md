The `KotlinSpringReactiveWebClientsGenerator` class is available in the [`@goast/kotlin`](https://www.npmjs.com/package/@goast/kotlin) NPM package and emits Spring WebFlux `WebClient`-based reactive clients.

## Purpose

The `KotlinSpringReactiveWebClientsGenerator` writes client code that calls someone else's OpenAPI-described API through Spring WebFlux's `WebClient`. It is the client-side counterpart of the [Kotlin Spring Controllers Generator](Kotlin%20Spring%20Controllers%20Generator), which writes the server side. Each operation gets a `suspend` extension function on `WebClient` that returns the response body as its model type, so you call it from a coroutine rather than working with `Mono` or `Flux` values. Choose it when your application already uses Spring WebFlux and you want non-blocking calls through `WebClient`; for a plain blocking client built on OkHttp, use the [Kotlin OkHttp3 Clients Generator](Kotlin%20OkHttp3%20Clients%20Generator) instead. Like the OkHttp3 generator, it reads its request and response types from the output of the [Kotlin Models Generator](Kotlin%20Models%20Generator), so that generator has to run first.

## Input

The `KotlinSpringReactiveWebClientsGenerator` requires the following input data:
- `kotlin.models`: The data published by the [`KotlinModelsGenerator`](Kotlin%20Models%20Generator). The generator uses the `type` of each schema to resolve the Kotlin types of parameters and response bodies. The `KotlinModelsGenerator` must run before this generator.

## Configuration

### Common generator configuration

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| outputDir | `string` | `'generated'` | The directory where the generated files should be saved. Client files are placed in a package-based subdirectory of it, and the `ApiRequestFile.kt` helper in an `infrastructure` subdirectory (see Output). |
| clearOutputDir | `boolean` | `true` | Whether to empty the output directory before generation starts. This happens once for the whole run, before any generator writes, so it also removes files that other generators or earlier runs left in `outputDir`. |
| existingFileBehavior | `'override' \| 'skip' \| 'error' \| 'count'` | `'error'` | What to do when a client file or the `ApiRequestFile.kt` helper already exists at its path. `'override'` overwrites it, `'skip'` leaves it untouched, `'error'` throws an error, and `'count'` writes the file to a `_1`-suffixed file name instead. |
| indent | `IndentOptions` | `{ type: 'spaces', count: 4 }` | The type of indentation to use. This Kotlin default replaces the core default of 2 spaces. Kotlin defaults are merged over the top-level generator configuration, so set `indent` in this generator's own configuration to change it. |
| newLine | `string` | `os.EOL` | The string to use for new lines in the generated files. |

### Common Kotlin generator configuration

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| typeNameCasing | `StringCasing \| StringCasingWithOptions` | `'pascal'` | The casing to use for the name of the generated requests object (`{ServiceName}_Requests`). This also determines the file name, since each client file is named after its object. |
| parameterNameCasing | `StringCasing \| StringCasingWithOptions` | `'camel'` | The casing to use for parameter names of the generated functions, including the request body parameter. |
| functionNameCasing | `StringCasing \| StringCasingWithOptions` | `'camel'` | The casing to use for the names of the generated functions. The `Request` and `Uri` helper functions are cased with it too. |
| propertyNameCasing | `StringCasing \| StringCasingWithOptions` | `'camel'` | No effect on this generator. |
| enumValueNameCasing | `StringCasing \| StringCasingWithOptions` | `'snake'` | The casing to use for enum constant names. This generator only references them in the default values of enum-typed parameters, so it should match the setting of the `KotlinModelsGenerator`. |
| constantNameCasing | `StringCasing \| StringCasingWithOptions` | `'snake'` | No effect on this generator. |
| globalImports | `string[]` | `'kotlin.*'`, `'kotlin.annotation.*'`, `'kotlin.collections.*'`, `'kotlin.comparisons.*'`, `'kotlin.io.*'`, `'kotlin.ranges.*'`, `'kotlin.sequences.*'`, `'kotlin.text.*'`, `'java.lang.*'`, `'kotlin.jvm.*'` | Imports that are not written to the generated files. Entries ending in `.*` exclude a whole package, other entries exclude one fully qualified type. **Note:** changing this currently has no effect. `KotlinFileBuilder` builds its `ImportCollection` without options, so only the default list above is applied. |
| includeSourceInDocs | `boolean` | `false` | Whether to include the source OpenAPI document path in the documentation comments of the generated endpoint functions. |
| springBootVersion | `3 \| 4` | `3` | The targeted Spring Boot major version. No effect on this generator: the generated code uses the same Spring WebFlux types for both values, and the generated output is identical. |

### `KotlinSpringReactiveWebClientsGenerator` configuration

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| packageName | `string` | `'com.openapi.generated'` | The base package name for the generated clients and the infrastructure package. |
| packageSuffix | `string \| ((service?: ApiService) => string)` | `'.api.client'` | The suffix appended to `packageName` (include the leading `.`). Can also be a function that receives the service and returns the suffix for that client. |
| infrastructurePackageName | `string \| { mode: 'append-package-name' \| 'append-full-package-name' \| 'replace'; value: string }` | `{ mode: 'append-full-package-name', value: '.infrastructure' }` | The package of the `ApiRequestFile` helper. A string is used as it is. With `'append-package-name'` the value is appended to `packageName`, with `'append-full-package-name'` it is appended to `packageName` plus `packageSuffix`, and with `'replace'` the value is used as the package name. |
| basePath | `string \| RegExp \| ((basePath: string, service: ApiService) => string)` | (none) | No effect on this generator. The request URIs are relative (the leading `/` of the endpoint path is removed), so the base URL is taken from the `WebClient` the functions are called on. |
| pathModifier | `RegExp \| ((path: string, endpoint: ApiEndpoint) => string)` | (none) | Modifies the endpoint path, after its leading `/` is removed, before it is written into the URI templates and the `Uri` functions. |
| serializerJsonInclude | `'always' \| 'non-null' \| 'non-absent' \| 'non-default' \| 'non-empty' \| 'use-defaults'` | `'non-absent'` | No effect on this generator. |
| preserveUriTemplate | `boolean` | `true` | Whether the request functions pass the URI template (for example `pets/{id}`) to `WebClient.uri` instead of an already expanded string. Spring then records the template in the observation context, which keeps the `uri` tag of `http.client.requests` bounded by the number of endpoints. Path parameter values are encoded as URI variables, so reserved characters such as `/`, `?`, `#` and `%` inside a value are percent-encoded. With `false`, the request functions pass the string returned by the `Uri` function instead. |

## Reactive return types

The generator does not emit `Mono` or `Flux`. Each operation is exposed as `suspend` extension functions on `WebClient`, and the response is read with Spring's coroutine extensions (`awaitBody`, `awaitBodilessEntity` and `awaitExchange`). For an operation named `getPet`, the generator emits:

- `getPet(...)`: A `suspend` function with the response body as its return type, for example `Pet`. It calls `retrieve()` and then `awaitBody<Pet>()`. The response schema is the first response with a 2xx status code, or a response without a status code. The return type is nullable if that schema is nullable. If the operation has no response schema, the function returns `Unit` and calls `awaitBodilessEntity()` instead.
- `getPet(..., responseHandler)`: A `suspend` overload with the signature `suspend fun <T : Any> WebClient.getPet(..., responseHandler: suspend (ClientResponse) -> T): T`. It calls `awaitExchange(responseHandler)`, so the caller handles the raw `ClientResponse`.
- `getPetRequest(...)`: Returns `RequestHeadersSpec<*>` without executing the request. It sets the HTTP method, the URI, the `Accept` header (only when there is a response schema), the `Content-Type` and body (for a request body), and the header parameters.
- `getPetUri(...)`: Returns the expanded URI as a `String`. It is generated whether or not `preserveUriTemplate` is enabled.

If an operation is deprecated, every generated function for it carries `@Deprecated("")`.

## Output

The `KotlinSpringReactiveWebClientsGenerator` generates the following Kotlin files:
- One file for each service (tag), placed at `{outputDir}/{packagePath}/{TypeName}.kt`. `{packagePath}` is the `packageName` followed by the `packageSuffix`, with `.` replaced by `/`. `{TypeName}` is the service name with `_Requests` appended, cased with `typeNameCasing`. With the default configuration this is `{outputDir}/com/openapi/generated/api/client/{TypeName}.kt`, for example `PetsRequests.kt`. Each file declares an `object` that holds the extension functions of the service's endpoints. Services named `exclude-from-generation` are skipped.
- A copy of the `ApiRequestFile.kt` helper, placed at `{outputDir}/{infrastructurePackagePath}/ApiRequestFile.kt`. With the default configuration this is `{outputDir}/com/openapi/generated/api/client/infrastructure/ApiRequestFile.kt`. It is the parameter type for `multipart/form-data` file parts.

Example of generated output for a service with a `GET` operation (abridged):

```kotlin
package com.openapi.generated.api.client

// ...

object PetsRequests {
    suspend fun WebClient.getPet(id: String): Pet {
        return this
            .getPetRequest(id)
            .retrieve()
            .awaitBody<Pet>()
    }

    suspend fun <T : Any> WebClient.getPet(id: String, responseHandler: suspend (ClientResponse) -> T): T {
        return this.getPetRequest(id).awaitExchange(responseHandler)
    }

    fun getPetUri(id: String): String {
        return UriComponentsBuilder.fromPath("pets/{id}")
            .buildAndExpand(mapOf("id" to id.toString()))
            .toUriString()
    }

    fun WebClient.getPetRequest(id: String): RequestHeadersSpec<*> {
        return this.method(HttpMethod.GET)
            .uri("pets/{id}", mapOf("id" to id.toString()))
            .accept(MediaType.APPLICATION_JSON)
    }

    // ...
}
```

It also provides the following data that can be used by subsequent generators:
- `kotlin.clients`: A record that maps the service id (`ApiService['id']`) to the following information about the generated requests object:
    - `typeName`: The name of the generated object, for example `PetsRequests`.
    - `packageName`: The package the object is declared in.

No file path, import or index file data is published.

## Extensibility

To extend the functionality of the `KotlinSpringReactiveWebClientsGenerator`, you have two options:

1. Create a class that extends the `DefaultKotlinSpringReactiveWebClientGenerator` class.
2. Create a class that implements the `KotlinSpringReactiveWebClientGenerator` interface.

You can use the custom implementation in two ways:

1. Initialize an instance of the `KotlinSpringReactiveWebClientsGenerator` with the custom class directly.
2. Create a new class that extends the `KotlinSpringReactiveWebClientsGenerator` and pass the custom implementation to its constructor.

These approaches allow you to customize and enhance the behavior of the `KotlinSpringReactiveWebClientsGenerator` to meet your specific requirements.

### Examples

#### Create a custom generator by extending the `DefaultKotlinSpringReactiveWebClientGenerator` class
```typescript
import { DefaultKotlinSpringReactiveWebClientGenerator } from '@goast/kotlin';

class CustomKotlinSpringReactiveWebClientGenerator extends DefaultKotlinSpringReactiveWebClientGenerator {
  // Implement custom methods and method overrides here
}
```

#### Create a custom generator by implementing the `KotlinSpringReactiveWebClientGenerator` interface
```typescript
import {
  KotlinSpringReactiveWebClientGenerator,
  KotlinSpringReactiveWebClientGeneratorContext,
  KotlinSpringReactiveWebClientGeneratorOutput
} from '@goast/kotlin';

class CustomKotlinSpringReactiveWebClientGenerator implements KotlinSpringReactiveWebClientGenerator {
  public generate(ctx: KotlinSpringReactiveWebClientGeneratorContext): KotlinSpringReactiveWebClientGeneratorOutput {
    // Implement custom generation logic here
  }
}
```

#### Use the custom generator directly
```typescript
import { Factory, OpenApiGenerator } from '@goast/core';
import { KotlinSpringReactiveWebClientsGenerator } from '@goast/kotlin';

new OpenApiGenerator({ outputDir: 'out' })
  .useValue(new KotlinSpringReactiveWebClientsGenerator(Factory.fromType(CustomKotlinSpringReactiveWebClientGenerator)))
  .parseAndGenerateFromDir('.openapi');
```

#### Use the custom generator by extending the `KotlinSpringReactiveWebClientsGenerator` class
```typescript
import { Factory, OpenApiGenerator } from '@goast/core';
import { KotlinSpringReactiveWebClientsGenerator } from '@goast/kotlin';

class CustomKotlinSpringReactiveWebClientsGenerator extends KotlinSpringReactiveWebClientsGenerator {
  constructor() {
    super(Factory.fromType(CustomKotlinSpringReactiveWebClientGenerator));
  }

  // Implement custom methods and method overrides here
}

new OpenApiGenerator({ outputDir: 'out' })
  .useType(CustomKotlinSpringReactiveWebClientsGenerator)
  .parseAndGenerateFromDir('.openapi');
```

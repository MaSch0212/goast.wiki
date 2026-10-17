The `KotlinSpringControllersGenerator` class is available in the [`@goast/kotlin`](https://www.npmjs.com/package/@goast/kotlin) NPM package.

## Purpose

The `KotlinSpringControllersGenerator` writes the server side of a Spring Boot API in Kotlin. For each service it generates an API interface that carries the Spring and Swagger annotations, a controller that routes requests to a delegate, and the delegate interface, which you implement with your business logic. If no delegate is registered, the default delegate answers with `501 Not Implemented`, so the endpoints exist before you write any logic. Use it when you are building a service that has to serve an API described by an OpenAPI document, as opposed to calling one: the [Kotlin OkHttp3 Clients Generator](Kotlin%20OkHttp3%20Clients%20Generator) and the [Kotlin Spring Reactive Web Clients Generator](Kotlin%20Spring%20Reactive%20Web%20Clients%20Generator) cover the client side. It reads the Kotlin type of every request and response body from the output of the [Kotlin Models Generator](Kotlin%20Models%20Generator), so that generator has to run before this one.

## Input

The `KotlinSpringControllersGenerator` requires the following input data:
- The output of the [Kotlin Models Generator](Kotlin%20Models%20Generator), read from `kotlin.models`. The type of every request and response body is looked up there, so the models generator must run first.
- The parsed services of the specification. Services named `exclude-from-generation` are removed before generation.

## Configuration

### Common generator configuration

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| outputDir | `string` | `'generated'` | The directory where the generated files should be saved. Files are placed in a package-based subdirectory of it (see Output). |
| clearOutputDir | `boolean` | `true` | Whether to empty the output directory before generation starts. This happens once for the whole run, before any generator writes, so it also removes files that other generators or earlier runs left in `outputDir`. |
| existingFileBehavior | `'override' \| 'skip' \| 'error' \| 'count'` | `'error'` | What to do when a generated file already exists at its path. `'override'` overwrites it, `'skip'` leaves it untouched, `'error'` throws an error, and `'count'` writes the file to a `_1`-suffixed file name instead. |
| indent | `IndentOptions` | `{ type: 'spaces', count: 4 }` | The type of indentation to use. This Kotlin default replaces the core default of 2 spaces. Kotlin defaults are merged over the top-level generator configuration, so set `indent` in this generator's own configuration to change it. |
| newLine | `string` | `os.EOL` | The string to use for new lines in the generated files. |

### Common Kotlin generator configuration

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| typeNameCasing | `StringCasing \| StringCasingWithOptions` | `'pascal'` | The casing to use for type names. It applies to the API interface, controller, delegate and response entity class names, and to `ApiExceptionHandler`. With the default, the service `deprecation` becomes `DeprecationApi`, and the file names follow the type names. |
| parameterNameCasing | `StringCasing \| StringCasingWithOptions` | `'camel'` | The casing to use for parameter names of the endpoint functions in the API interface and the delegate interface. |
| functionNameCasing | `StringCasing \| StringCasingWithOptions` | `'camel'` | The casing to use for function names. It applies to the endpoint functions of the API interface and the delegate interface, and to the status code factory functions of the response entity classes, which are named after the reason phrase (such as `badRequest`). |
| propertyNameCasing | `StringCasing \| StringCasingWithOptions` | `'camel'` | The casing to use for property names. In this generator it applies to the service name in the base path property prefix, `openapi.{service}` (see Output). |
| enumValueNameCasing | `StringCasing \| StringCasingWithOptions` | `'snake'` | No effect on this generator, because it does not declare enums. Enum types come from the models generator. |
| constantNameCasing | `StringCasing \| StringCasingWithOptions` | `'snake'` | The casing to use for constant names. It applies to the path constants in the companion object of the API interface, which are named after the endpoint followed by `_path`, such as `DEPRECATED_OP_PATH`. |
| globalImports | `string[]` | `'kotlin.*'`, `'kotlin.annotation.*'`, `'kotlin.collections.*'`, `'kotlin.comparisons.*'`, `'kotlin.io.*'`, `'kotlin.ranges.*'`, `'kotlin.sequences.*'`, `'kotlin.text.*'`, `'java.lang.*'`, `'kotlin.jvm.*'` | Imports that are not written to the generated files. Entries ending in `.*` exclude a whole package but not its subpackages, other entries exclude one fully qualified type. **Note:** changing this currently has no effect. `KotlinFileBuilder` builds its `ImportCollection` without options, so only the default list above is applied. |
| includeSourceInDocs | `boolean` | `false` | Whether to add the source OpenAPI document path to the documentation comments of the endpoint functions in the API interface and the delegate interface. |
| springBootVersion | `3 \| 4` | `3` | The targeted Spring Boot major version. It changes the generic bounds and nullability of the response entity classes and the default response types of the delegate functions. It does not change packages or Jackson output. See Spring Boot 3 vs 4 below. |

### `KotlinSpringControllersGenerator` configuration

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| packageName | `string` | `'com.openapi.generated'` | The base package name. Combined with `packageSuffix`, it gives the package of each service's files and of the shared `ApiExceptionHandler`. |
| packageSuffix | `string \| ((service: ApiService \| null) => string)` | `'.api'` | The suffix appended to `packageName`, including the leading `.`. A function receives each service and returns the suffix for that service's files. It receives `null` when `ApiExceptionHandler` is placed, because no service is in scope there. |
| basePath | `string \| RegExp \| ((basePath: string, service: ApiService) => string)` | `undefined` | The base path of each service. It becomes the default of the `${...base-path:...}` placeholder in the `@RequestMapping` annotations, so Spring can still override it with a property. A string replaces the base path verbatim. A regular expression is matched against the base path, and its first match replaces it; without a match the base path is kept. A function receives the base path and the service and returns the new base path. When not set, the URL of the first `server` in the service's document is used, or `/` when there is none. |
| pathModifier | `RegExp \| ((path: string, endpoint: ApiEndpoint) => string)` | `undefined` | Rewrites the path of each endpoint before it is written to the path constants of the API interface. A regular expression is matched against the path, and its first match becomes the new path; without a match the path is kept. A function receives the path and the endpoint and returns the new path. |
| addSwaggerAnnotations | `boolean` | `true` | Whether the API interface gets Swagger annotations: `@Operation`, `@ApiResponses` and `@Parameter` on its endpoint functions and parameters. `@Parameter` also carries the default value and the allowed values of enum parameters in its `schema` argument. Controllers and delegate interfaces get none of them. |
| addJakartaValidationAnnotations | `boolean` | `true` | Whether Jakarta annotations are added. `@Valid` goes on each parameter whose type is not from the `kotlin` or `java` packages, and `@Generated` goes on the controller and the delegate interface. |
| arrayType | `'list' \| 'flux'` | `'flux'` | How array request bodies (including multipart parts) and array response bodies are written. `'flux'` writes `Flux<T>`, and `'list'` keeps `List<T>`. Query, path and header parameters are not affected. |
| suspendingFunctions | `boolean` | `true` | Whether the endpoint functions of the API interface and the delegate interface, and `handleApiException` of `ApiExceptionHandler`, get the `suspend` modifier. |
| strictResponseEntities | `boolean` | `false` | Whether each endpoint gets its own `{Endpoint}ResponseEntity` class, nested in the API interface, with a static factory function for each status code. The delegate function of that endpoint then returns this class, and its default body is the 501 entity of the class. An operation's `x-strict-response` extension, when set, overrides this setting for that endpoint. |
| defaultStatusCodes | `number[]` | `[400, 401, 403, 500, 501]` | The status codes that get a static factory function in each response entity class, named after their reason phrase (such as `badRequest`). Code 501 is always added, as are the codes of the endpoint's own responses. Only used when response entity classes are generated, see `strictResponseEntities`. |

## Spring Boot 3 vs 4

`springBootVersion` changes only the response entity classes and the default response types of the delegate functions. The Spring types are imported from the same packages for both values, and this generator emits no Jackson types, so neither the package names nor the Jackson output change. The Jackson switch that `springBootVersion` also controls for other Kotlin generators, such as the OkHttp3 clients, has no effect here.

The changes are these:

| Generated code | `springBootVersion: 3` | `springBootVersion: 4` |
| --- | --- | --- |
| Type parameter of `{Endpoint}ResponseEntity` (with `strictResponseEntities: true`) | `<T>` | `<T : Any>` |
| Body parameter of `{Endpoint}ResponseEntity` | `body: T` | `body: T?` |
| Status code factory without a body, such as `ok()` | `{Endpoint}ResponseEntity<Unit?>(null, 200, headers)` | `{Endpoint}ResponseEntity<Unit>(null, 200, headers)` |
| Delegate return type when the response bodies differ (with `strictResponseEntities: false`) | `ResponseEntity<Any?>` | `ResponseEntity<Any>` |

Spring Boot 4 targets Spring Framework 7, whose `ResponseEntity<T>` is bounded by a non-null `Any`. The `T?` body parameter keeps responses without a body legal under that bound.

## Output

The `KotlinSpringControllersGenerator` generates the following Kotlin files for each service:
- The API interface at `{outputDir}/{packagePath}/{Service}Api.kt`.
- The controller at `{outputDir}/{packagePath}/{Service}ApiController.kt`.
- The delegate interface at `{outputDir}/{packagePath}/{Service}ApiDelegate.kt`.

`{packagePath}` is `packageName` followed by the service's `packageSuffix`, with each `.` replaced by `/`. `{Service}` is the service name converted with `typeNameCasing`. With the default configuration, the service `deprecation` produces `{outputDir}/com/openapi/generated/api/DeprecationApi.kt`, `DeprecationApiController.kt` and `DeprecationApiDelegate.kt`. The response entity classes are not in files of their own. When `strictResponseEntities` is enabled, they are nested in the API interface.

Once per run it also writes `{outputDir}/{basePackagePath}/ApiExceptionHandler.kt`. The base package is `packageName` followed by the `packageSuffix` for no service, which is `com/openapi/generated/api` with the default configuration. The API interface passes exceptions thrown by the delegate to `handleApiException` when the controller has an exception handler, and rethrows them otherwise.

Example of generated output for a service `deprecation` with the default configuration (abridged):

```kotlin
package com.openapi.generated.api

@Validated
@RequestMapping("\${api.base-path:/}")
interface DeprecationApi {
    companion object {
        const val DEPRECATED_OP_PATH = "/deprecated-op"
        // ...
    }

    fun getDelegate(): DeprecationApiDelegate = object : DeprecationApiDelegate {}

    fun getExceptionHandler(): ApiExceptionHandler? = null

    /**
     * This operation is deprecated.
     */
    @Operation(operationId = "deprecatedOp", description = "This operation is deprecated.", deprecated = true)
    @ApiResponses(value = [ApiResponse(responseCode = "200", description = "OK.", content = [Content()])])
    @RequestMapping(method = [RequestMethod.GET], value = [DEPRECATED_OP_PATH])
    suspend fun deprecatedOp(): ResponseEntity<*> {
        try {
            return getDelegate().deprecatedOp()
        } catch (e: Throwable) {
            return getExceptionHandler()?.handleApiException(e) ?: throw e
        }
    }

    // ...
}
```

The controller implements the API interface and forwards to the delegate. Its delegate is optional, so when no implementation is registered the default delegate answers with `501 Not Implemented`:

```kotlin
package com.openapi.generated.api

import jakarta.annotation.Generated
import org.springframework.beans.factory.annotation.Autowired
import org.springframework.stereotype.Controller
import org.springframework.web.bind.annotation.RequestMapping

@Generated(value = ["com.goast.kotlin.spring-service-generator"])
@Controller
@RequestMapping("\${openapi.deprecation.base-path:/}")
class DeprecationApiController(
    @Autowired(required = false)
    delegate: DeprecationApiDelegate?,

    @Autowired(required = false)
    private val exceptionHandler: ApiExceptionHandler?
) : DeprecationApi {
    private val delegate = delegate ?: object : DeprecationApiDelegate {}

    override fun getDelegate(): DeprecationApiDelegate = delegate

    override fun getExceptionHandler(): ApiExceptionHandler? = exceptionHandler
}
```

It also provides the following data that can be used by subsequent generators:
- `kotlin.services`: A record that maps the service id (`ApiService['id']`) to the following information about the generated files. Each entry is a `KotlinImport` (`{ typeName, packageName }`):
    - `apiInterface`: The API interface.
    - `apiController`: The controller.
    - `apiDelegate`: The delegate interface.

The response entity classes and `ApiExceptionHandler` are not published.

## Extensibility

To extend the functionality of the `KotlinSpringControllersGenerator`, you have two options:

1. Create a class that extends the `DefaultKotlinSpringControllerGenerator` class.
2. Create a class that implements the `KotlinSpringControllerGenerator` interface.

You can use the custom implementation in two ways:

1. Initialize an instance of the `KotlinSpringControllersGenerator` with the custom class directly.
2. Create a new class that extends the `KotlinSpringControllersGenerator` and pass the custom implementation to its constructor.

These approaches allow you to customize and enhance the behavior of the `KotlinSpringControllersGenerator` to meet your specific requirements.

### Examples

#### Create a custom generator by extending the `DefaultKotlinSpringControllerGenerator` class
```typescript
import { DefaultKotlinSpringControllerGenerator } from '@goast/kotlin';

class CustomKotlinSpringControllerGenerator extends DefaultKotlinSpringControllerGenerator {
  // Implement custom methods and method overrides here
}
```

#### Create a custom generator by implementing the `KotlinSpringControllerGenerator` interface
```typescript
import {
  KotlinServiceGeneratorContext,
  KotlinServiceGeneratorOutput,
  KotlinSpringControllerGenerator
} from '@goast/kotlin';

class CustomKotlinSpringControllerGenerator implements KotlinSpringControllerGenerator {
  public generate(ctx: KotlinServiceGeneratorContext): KotlinServiceGeneratorOutput {
    // Implement custom generation logic here
  }
}
```

#### Use the custom generator directly
```typescript
import { Factory, OpenApiGenerator } from '@goast/core';
import { KotlinSpringControllersGenerator } from '@goast/kotlin';

new OpenApiGenerator({ outputDir: 'out' })
  .useValue(new KotlinSpringControllersGenerator(Factory.fromType(CustomKotlinSpringControllerGenerator)))
  .parseAndGenerateFromDir('.openapi');
```

#### Use the custom generator by extending the `KotlinSpringControllersGenerator` class
```typescript
import { Factory, OpenApiGenerator } from '@goast/core';
import { KotlinSpringControllersGenerator } from '@goast/kotlin';

class CustomKotlinSpringControllersGenerator extends KotlinSpringControllersGenerator {
  constructor() {
    super(Factory.fromType(CustomKotlinSpringControllerGenerator));
  }

  // Implement custom methods and method overrides here
}

new OpenApiGenerator({ outputDir: 'out' })
  .useType(CustomKotlinSpringControllersGenerator)
  .parseAndGenerateFromDir('.openapi');
```

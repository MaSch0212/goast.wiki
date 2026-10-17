The `KotlinModelsGenerator` class is available in the [`@goast/kotlin`](https://www.npmjs.com/package/@goast/kotlin) NPM package.

## Purpose

The `KotlinModelsGenerator` turns the schemas of your OpenAPI document into Kotlin model types: `data class`es for objects, `enum class`es for enumerations, and built-in Kotlin types such as `String`, `List<...>` or `Map<String, ...>` for everything else. Each model that needs its own declaration gets a file of its own, annotated for Jackson, Jakarta Validation and Swagger by default. Use it when you want typed request and response bodies in Kotlin, whether you are writing a server that implements the API or a client that calls it. The other Kotlin generators depend on its output: the [Kotlin OkHttp3 Clients Generator](Kotlin%20OkHttp3%20Clients%20Generator), the [Kotlin Spring Controllers Generator](Kotlin%20Spring%20Controllers%20Generator) and the [Kotlin Spring Reactive Web Clients Generator](Kotlin%20Spring%20Reactive%20Web%20Clients%20Generator) read the Kotlin type of each body and parameter from it, so this generator has to run before them. See [Generation Pipeline](Generation%20Pipeline) for how the generators are chained.

## Input

The `KotlinModelsGenerator` does not use any input data.

## Configuration

### Common generator configuration

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| outputDir | `string` | `'generated'` | The directory where the generated files should be saved. Model files are placed in a package-based subdirectory of it (see Output). |
| clearOutputDir | `boolean` | `true` | Whether to empty the output directory before generation starts. This happens once for the whole run, before any generator writes, so it also removes files that other generators or earlier runs left in `outputDir`. |
| existingFileBehavior | `'override' \| 'skip' \| 'error' \| 'count'` | `'error'` | What to do when a model file already exists at its path. `'override'` overwrites it, `'skip'` leaves it untouched, `'error'` throws an error, and `'count'` writes the model to a `_1`-suffixed file name instead. |
| indent | `IndentOptions` | `{ type: 'spaces', count: 4 }` | The type of indentation to use. This Kotlin default replaces the core default of 2 spaces. Kotlin defaults are merged over the top-level generator configuration, so set `indent` in this generator's own configuration to change it. |
| newLine | `string` | `os.EOL` | The string to use for new lines in the generated files. |

### Common Kotlin generator configuration

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| typeNameCasing | `StringCasing \| StringCasingWithOptions` | `'pascal'` | The casing to use for type names. This also determines the file names, since each model file is named after its type. |
| parameterNameCasing | `StringCasing \| StringCasingWithOptions` | `'camel'` | The casing to use for parameter names. In this generator it only applies to the parameters of the generated `set` function for `additionalProperties`. |
| functionNameCasing | `StringCasing \| StringCasingWithOptions` | `'camel'` | The casing to use for function names. In this generator it applies to the generated `set` and `getMap` functions for `additionalProperties`. |
| propertyNameCasing | `StringCasing \| StringCasingWithOptions` | `'camel'` | The casing to use for property names. Also used for the `value` property of enums and the `additionalProperties` property. |
| enumValueNameCasing | `StringCasing \| StringCasingWithOptions` | `'snake'` | The casing to use for enum constant names. With the default, the value `available` becomes `AVAILABLE`. |
| constantNameCasing | `StringCasing \| StringCasingWithOptions` | `'snake'` | The casing to use for constant names. No effect on this generator. |
| globalImports | `string[]` | `'kotlin.*'`, `'kotlin.annotation.*'`, `'kotlin.collections.*'`, `'kotlin.comparisons.*'`, `'kotlin.io.*'`, `'kotlin.ranges.*'`, `'kotlin.sequences.*'`, `'kotlin.text.*'`, `'java.lang.*'`, `'kotlin.jvm.*'` | Imports that are not written to the generated files. Entries ending in `.*` exclude a whole package, other entries exclude one fully qualified type. **Note:** changing this currently has no effect. `KotlinFileBuilder` builds its `ImportCollection` without options, so only the default list above is applied. |
| includeSourceInDocs | `boolean` | `false` | Whether to include the source OpenAPI document path in the documentation comments of generated classes, interfaces, enums and interface properties. |
| springBootVersion | `3 \| 4` | `3` | The targeted Spring Boot major version. No effect on this generator: the Jackson annotations it emits come from `com.fasterxml.jackson.annotation` for both values, so the output does not change. |

### `KotlinModelsGenerator` configuration

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| packageName | `string` | `'com.openapi.generated'` | The base package name for generated models. |
| packageSuffix | `string \| ((schema: ApiSchema) => string)` | `'.model'` | The suffix appended to `packageName` (include the leading `.`). Can also be a function that receives the schema and returns the suffix for that model. |
| oneOfBehavior | `'treat-as-any-of' \| 'treat-as-all-of'` | `'treat-as-any-of'` | Determines how `oneOf` schemas should be treated.<ul><li>**`'treat-as-any-of'`**: Treat `oneOf` schemas as `anyOf` schemas.<li>**`'treat-as-all-of'`**: Treat `oneOf` schemas as `allOf` schemas.</ul> |
| emptyObjectTypeBehavior | `'use-any' \| 'generate-empty-class'` | `'generate-empty-class'` | Determines how object schemas without properties should be treated.<ul><li>**`'use-any'`**: Type empty object schemas as `Any` and generate no file for them.<li>**`'generate-empty-class'`**: Generate an empty class for empty object schemas. The class is a plain class, not a `data class`.</ul> |
| addJacksonAnnotations | `boolean` | `true` | Whether to add Jackson annotations (`@JsonProperty`, `@JsonPropertyDescription`, `@JsonInclude`, `@JsonClassDescription`, `@JsonTypeInfo` and `@JsonSubTypes`) to generated models. Enum constants keep their `@JsonProperty` annotation, and `additionalProperties` members keep `@JsonIgnore`, `@JsonAnySetter` and `@JsonAnyGetter`, regardless of this setting. |
| addJakartaValidationAnnotations | `boolean` | `true` | Whether to add Jakarta Validation annotations (`@Pattern`, `@NotEmpty`, `@Size`, `@Min`, `@Max` and `@Valid`) to generated models. |
| addSwaggerAnnotations | `boolean` | `true` | Whether to add Swagger `@Schema` annotations to the constructor parameters of generated classes. Interface properties do not receive them. |

## Output

The `KotlinModelsGenerator` generates the following Kotlin files:
- One file for each model that gets its own type declaration, placed at `{outputDir}/{packagePath}/{TypeName}.kt`. `{packagePath}` is the model's package (`packageName` followed by `packageSuffix`) with `.` replaced by `/`. With the default configuration this is `{outputDir}/com/openapi/generated/model/{TypeName}.kt`.

Which schemas get a file:
- Enum schemas get a file.
- Object schemas with properties get a file. Discriminated base schemas always get one.
- Composed schemas (`allOf`, `anyOf`, `oneOf`) get a file only when they resolve to an object.
- Empty object schemas that allow additional properties are typed as `Map<String, ...>` and get no file. Other empty object schemas follow `emptyObjectTypeBehavior`.
- Other schemas are mapped to a built-in Kotlin type (for example `String`, `List<...>`, `Map<String, ...>` or `Any`) and get no file.
- Schemas that exist only as `anyOf` or `allOf` members get no file and resolve to a nullable `Any`.
- The schema of a `multipart/form-data` request body gets no file.
- No index file is generated.

Example of generated output for an enum schema `PetStatus` with the default configuration:

```kotlin
package com.openapi.generated.model

import com.fasterxml.jackson.annotation.JsonProperty

enum class PetStatus(val value: String) {
    @JsonProperty("available")
    AVAILABLE("available"),

    @JsonProperty("pending")
    PENDING("pending"),

    @JsonProperty("sold")
    SOLD("sold");

    companion object {
        fun fromValue(value: String): PetStatus? =
            when(value) {
                "available" -> AVAILABLE
                "pending" -> PENDING
                "sold" -> SOLD
                else -> null
            }
    }
}
```

Example of generated output for an object schema (abridged):

```kotlin
data class Pet(
    @Schema(required = true)
    @param:JsonProperty("id", required = true)
    @get:JsonProperty("id", required = true)
    val id: String,

    @Schema
    @param:JsonProperty("age")
    @get:JsonProperty("age")
    val age: Int? = null,

    @field:Valid
    @Schema
    @param:JsonProperty("status")
    @get:JsonProperty("status")
    val status: PetStatus? = null,

    // ...
)
```

It also provides the following data that can be used by subsequent generators:
- `kotlin.models`: A record that maps the schema id (`ApiSchema['id']`) to the following information about the generated model:
    - `type`: A Kotlin type reference (`kt.Reference<SourceBuilder>`) to the type the schema maps to. For a model with its own file, this refers to the generated class, interface or enum in its package. For any other schema, it refers to the built-in type the schema was mapped to.

No file path, import or index file data is published.

## Extensibility

To extend the functionality of the `KotlinModelsGenerator`, you have two options:

1. Create a class that extends the `DefaultKotlinModelGenerator` class.
2. Create a class that implements the `KotlinModelGenerator` interface.

You can use the custom implementation in two ways:

1. Initialize an instance of the `KotlinModelsGenerator` with the custom class directly.
2. Create a new class that extends the `KotlinModelsGenerator` and pass the custom implementation to its constructor.

These approaches allow you to customize and enhance the behavior of the `KotlinModelsGenerator` to meet your specific requirements.

### Examples

#### Create a custom generator by extending the `DefaultKotlinModelGenerator` class
```typescript
import { DefaultKotlinModelGenerator } from '@goast/kotlin';

class CustomKotlinModelGenerator extends DefaultKotlinModelGenerator {
  // Implement custom methods and method overrides here
}
```

#### Create a custom generator by implementing the `KotlinModelGenerator` interface
```typescript
import {
  KotlinModelGenerator,
  KotlinModelGeneratorContext,
  KotlinModelGeneratorOutput
} from '@goast/kotlin';

class CustomKotlinModelGenerator implements KotlinModelGenerator {
  public generate(ctx: KotlinModelGeneratorContext): KotlinModelGeneratorOutput {
    // Implement custom generation logic here
  }
}
```

#### Use the custom generator directly
```typescript
import { Factory, OpenApiGenerator } from '@goast/core';
import { KotlinModelsGenerator } from '@goast/kotlin';

new OpenApiGenerator({ outputDir: 'out' })
  .useValue(new KotlinModelsGenerator(Factory.fromType(CustomKotlinModelGenerator)))
  .parseAndGenerateFromDir('.openapi');
```

#### Use the custom generator by extending the `KotlinModelsGenerator` class
```typescript
import { Factory, OpenApiGenerator } from '@goast/core';
import { KotlinModelsGenerator } from '@goast/kotlin';

class CustomKotlinModelsGenerator extends KotlinModelsGenerator {
  constructor() {
    super(Factory.fromType(CustomKotlinModelGenerator));
  }

  // Implement custom methods and method overrides here
}

new OpenApiGenerator({ outputDir: 'out' })
  .useType(CustomKotlinModelsGenerator)
  .parseAndGenerateFromDir('.openapi');
```

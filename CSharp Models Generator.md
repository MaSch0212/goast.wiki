The `CSharpModelsGenerator` class is available in the [`@goast/csharp`](https://www.npmjs.com/package/@goast/csharp) NPM package.

## Purpose

The `CSharpModelsGenerator` turns the schemas of your OpenAPI document into C# types: `sealed record`s for objects, `enum`s for enumerations, and abstract records for polymorphic bases. Properties carry `[JsonPropertyName]` attributes with their wire names, so the types serialize with **System.Text.Json** exactly as the specification describes. Required properties use the `required` keyword, and optional ones are nullable and left out of the JSON when `null`, so an absent value stays absent. Use it when you want typed request and response bodies in .NET, for a server as well as for a client. All other C# generators read the C# type of each body and parameter from its output, so this generator has to run before them. See [Generation Pipeline](Generation%20Pipeline) for how the generators are chained.

## Usage

```typescript
import { OpenApiGenerator } from '@goast/core';
import { CSharpModelsGenerator } from '@goast/csharp';

async function main() {
  await new OpenApiGenerator({ outputDir: '.api' })
    .useType(CSharpModelsGenerator, { rootNamespace: 'Acme.Pets' })
    .parseAndGenerateFromDir('.openapi');
}

main();
```

## Input

The `CSharpModelsGenerator` does not use any input data.

## Configuration

### Common C# generator configuration

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| rootNamespace | `string` | `'OpenApi.Generated'` | The root namespace of all generated code. Every generator appends its own `namespaceSuffix` to it. |
| typeNameCasing | `StringCasing \| StringCasingWithOptions` | `'pascal'` | The casing of generated type names. |
| propertyNameCasing | `StringCasing \| StringCasingWithOptions` | `'pascal'` | The casing of generated property names. |
| parameterNameCasing | `StringCasing \| StringCasingWithOptions` | `'camel'` | The casing of generated parameter names. |
| methodNameCasing | `StringCasing \| StringCasingWithOptions` | `'pascal'` | The casing of generated method names. |
| enumValueNameCasing | `StringCasing \| StringCasingWithOptions` | `'pascal'` | The casing of generated enum member names. |
| globalUsings | `string[]` | `[]` | Namespaces that are already imported project-wide (for example through `<Using Include="..." />` or `ImplicitUsings`). No `using` directive is emitted for them. |
| includeSourceInDocs | `boolean` | `false` | Whether to include the source OpenAPI document path in the generated documentation comments. |
| indent | `IndentOptions` | `{ type: 'spaces', count: 4 }` | The type of indentation to use. |
| outputDir | `string` | `'generated'` | The directory where the generated files should be saved. Each generator writes into its own subdirectory of it (see Output). |
| clearOutputDir | `boolean` | `true` | Whether to empty the output directory before generation starts. This happens once for the whole run, before any generator writes, so it also removes files that other generators or earlier runs left in `outputDir`. |
| existingFileBehavior | `'override' \| 'skip' \| 'error' \| 'count'` | `'error'` | What to do when a generated file already exists at its path. `'override'` overwrites it, `'skip'` leaves it untouched, `'error'` throws an error, and `'count'` writes the file to a `_1`-suffixed file name instead. |
| newLine | `string` | `os.EOL` | The string to use for new lines in the generated files. |

### `CSharpModelsGenerator` configuration

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| namespaceSuffix | `string \| ((schema: ApiSchema) => string)` | `'.Models'` | The suffix appended to `rootNamespace`. A function receives the schema and returns the suffix. |
| modelsDir | `string` | `'Models'` | The directory (relative to `outputDir`) the model files are written to. |
| immutableTypes | `boolean` | `true` | When `true`, properties are `{ get; init; }`, arrays are `IReadOnlyList<T>` and maps are `IReadOnlyDictionary<string, T>`. When `false`, properties are `{ get; set; }`, arrays are `List<T>` and maps are `Dictionary<string, T>`. |
| oneOfBehavior | `'treat-as-any-of' \| 'treat-as-all-of'` | `'treat-as-any-of'` | Determines how `oneOf` schemas should be treated.<ul><li>**`'treat-as-any-of'`**: Treat `oneOf` schemas as `anyOf` schemas.<li>**`'treat-as-all-of'`**: Treat `oneOf` schemas as `allOf` schemas.</ul> |
| emptyObjectTypeBehavior | `'use-any' \| 'generate-empty-class'` | `'generate-empty-class'` | Determines how object schemas without properties should be treated.<ul><li>**`'use-any'`**: Use `JsonElement` for empty object schemas.<li>**`'generate-empty-class'`**: Generate an empty record for empty object schemas.</ul> |
| addDataAnnotations | `boolean` | `true` | Whether to add `System.ComponentModel.DataAnnotations` attributes (`[StringLength]`, `[Range]`, ...) to the generated models. |

## Output

The `CSharpModelsGenerator` writes one file per model that gets its own type declaration, to `{outputDir}/{modelsDir}/{Type}.cs`, in the namespace `{rootNamespace}{namespaceSuffix}`. With the default configuration and `outputDir: '.api'`, the models are written to `.api/Models/` in the namespace `OpenApi.Generated.Models`.

What is generated:
- Objects become `public sealed record` types, or a non-sealed `record` if other types derive from it.
- Enums become a C# `enum` with a `JsonStringEnumConverter<T>` and a `[JsonStringEnumMemberName]` for each member.
- Discriminated `oneOf` and `allOf` bases become an `abstract record` with `[JsonPolymorphic]` and one `[JsonDerivedType]` per mapping, and the subtypes derive from it.
- `additionalProperties` become a `[JsonExtensionData]` property.
- Descriptions become XML documentation comments, and deprecated schemas and properties get `[Obsolete]`.

The C# type of a schema:

| Schema | C# type |
| --- | --- |
| `boolean` | `bool` |
| `integer` | `int` for format `int32`, `long` for format `int64` |
| `number` | `float` for format `float`, `decimal` for format `decimal`, otherwise `double` |
| `string` | `DateTimeOffset` for `date-time`, `DateOnly` for `date`, `TimeOnly` for `time`, `Guid` for `uuid`, `Uri` for `uri`, `byte[]` for `byte`, `Stream` for `binary` in bodies, otherwise `string` |
| `array` | `IReadOnlyList<T>` (`List<T>` if `immutableTypes` is `false`) |
| `object` with additional properties | `IReadOnlyDictionary<string, T>` (`Dictionary<string, T>` if `immutableTypes` is `false`) |
| free-form `object` | `JsonElement` |

Example of generated output for an enum schema `PetStatus` (from the kitchen-sink integration test):

```csharp
[JsonConverter(typeof(JsonStringEnumConverter<PetStatus>))]
public enum PetStatus
{
    [JsonStringEnumMemberName("available")]
    Available,

    [JsonStringEnumMemberName("pending")]
    Pending,

    [JsonStringEnumMemberName("sold")]
    Sold
}
```

Example of generated output for an object schema `Pet` (from the kitchen-sink integration test, shortened):

```csharp
public sealed record Pet
{
    [JsonPropertyName("id")]
    public required string Id { get; init; }

    [JsonPropertyName("nickname")]
    [JsonIgnore(Condition = JsonIgnoreCondition.WhenWritingNull)]
    public string? Nickname { get; init; }

    [JsonPropertyName("status")]
    [JsonIgnore(Condition = JsonIgnoreCondition.WhenWritingNull)]
    public PetStatus? Status { get; init; }

    [JsonPropertyName("birthDate")]
    [JsonIgnore(Condition = JsonIgnoreCondition.WhenWritingNull)]
    public DateOnly? BirthDate { get; init; }

    [JsonPropertyName("toys")]
    [JsonIgnore(Condition = JsonIgnoreCondition.WhenWritingNull)]
    public IReadOnlyList<Toy>? Toys { get; init; }
}
```

The rules that shape the record:
- Every property has a `[JsonPropertyName]` with its name on the wire.
- A required property uses the `required` keyword. A required property that is also nullable becomes `required T?`.
- An optional property is nullable and has `[JsonIgnore(Condition = JsonIgnoreCondition.WhenWritingNull)]`, so it is left out of the JSON when it is `null`. A property with a default value gets it as initializer and is always written.
- With `addDataAnnotations`, constraints such as `maxLength`, `minimum` or `pattern` become `[StringLength]`, `[Range]`, `[RegularExpression]` and similar attributes.

The models generator also publishes the following data that can be used by subsequent generators:
- `csharp.models`: A record that maps the schema id (`ApiSchema['id']`) to the following information about the generated model:
    - `type`: A C# type reference (`cs.Reference<SourceBuilder>`) to the type the schema maps to.

## Limitations

- `oneOf` schemas without a discriminator are not decoded into the matching variant. They follow `oneOfBehavior` and become one record with merged properties. There are no custom union converters.
- Only System.Text.Json is supported. Newtonsoft.Json, NativeAOT source-generated `JsonSerializerContext` and target frameworks below .NET 10 are not.

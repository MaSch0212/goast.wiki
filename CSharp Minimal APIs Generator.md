The `CSharpMinimalApisGenerator` class is available in the [`@goast/csharp`](https://www.npmjs.com/package/@goast/csharp) NPM package.

## Purpose

The `CSharpMinimalApisGenerator` writes the server side of an API as ASP.NET Core minimal APIs. For each tag of the specification it generates an abstract `<Tag>ApiBase` class that declares one handler method per operation, and a `Map<Tag>Api` extension method that maps the routes. For each operation it also generates a result type. The routes decode the request, resolve your implementation from dependency injection, call the handler, and turn the result it returns into the response. You only write the business logic, by deriving from the base class and registering it. Use it when you are building an ASP.NET Core service with minimal APIs that has to serve an API described by an OpenAPI document. The generator depends on the [C# Models Generator](CSharp%20Models%20Generator), which provides the types of the request and response bodies, so that generator has to run before this one. See [Generation Pipeline](Generation%20Pipeline) for how the generators are chained.

## Usage

```typescript
import { OpenApiGenerator } from '@goast/core';
import { CSharpMinimalApisGenerator, CSharpModelsGenerator } from '@goast/csharp';

async function main() {
  await new OpenApiGenerator({ outputDir: '.api' })
    .useType(CSharpModelsGenerator)
    .useType(CSharpMinimalApisGenerator)
    .parseAndGenerateFromDir('.openapi');
}

main();
```

## Input

The `CSharpMinimalApisGenerator` requires the following input data:
- The output of the [C# Models Generator](CSharp%20Models%20Generator), read from `csharp.models`. The C# type of every request body, response body and parameter is looked up there, so the models generator must run first.
- The parsed services of the specification, one per tag.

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

### `CSharpMinimalApisGenerator` configuration

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| namespaceSuffix | `string \| ((service: ApiService \| null) => string)` | `'.MinimalApis'` | The suffix appended to `rootNamespace` to get the namespace of the generated code. A function receives the service (or `null`) and returns the suffix. |
| minimalApisDir | `string` | `'MinimalApis'` | The directory (relative to `outputDir`) the generated files are written to. |
| mode | `'strict'` | `'strict'` | How responses are treated. Only `strict` exists today: a handler returns the generated result type of its endpoint and can only produce documented responses. |
| basePath | `string \| RegExp \| ((basePath: string, service: ApiService) => string)` | `undefined` | The base path every route of a service is placed under. By default it is the path of the first server URL of the API description. A string replaces it, a regular expression picks the first match in it, and a function computes it. |
| pathModifier | `RegExp \| ((path: string, endpoint: ApiEndpoint) => string)` | `undefined` | Changes the path of an operation before it becomes a route. A regular expression is matched against the path, and a function receives the path and the endpoint and returns the new path. |

## Output

The `CSharpMinimalApisGenerator` writes the following C# files to `{outputDir}/{minimalApisDir}`, in the namespace `{rootNamespace}{namespaceSuffix}` (`OpenApi.Generated.MinimalApis` by default):
- One `{Tag}ApiBase.cs` for each tag, such as `PetsApiBase.cs`. It holds the abstract class with one abstract handler method per operation.
- One `{Tag}ApiEndpointRouteBuilderExtensions.cs` for each tag, with the static `Map{Tag}Api` extension method.
- One `{Operation}Result.cs` for each operation, such as `GetPetResult.cs`. It holds the strict result type of the operation.
- The helper types the routes use: `ApiHttpResult`, `ApiRequestSupport`, `ApiResponseSupport`, `ApiJsonSupport` and `ApiRequestException`. They are the same for every API.

Every route returns a generated `IResult`, not a typed `Results<...>`, so that the response is written exactly as the contract says. The OpenAPI metadata of a route is declared with `.WithName`, `.WithTags`, `.Produces` and `.Accepts`.

Excerpt of the generated code for the tag `Pets` of the kitchen-sink integration test (abridged):

```csharp
public abstract class PetsApiBase
{
    public abstract Task<GetPetResult> GetPetAsync(string id, CancellationToken cancellationToken);
    // ...
}

public static class PetsApiEndpointRouteBuilderExtensions
{
    public static RouteGroupBuilder MapPetsApi(this IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("");

        group.MapGet("pets/{id}", GetPetEndpoint)
            .WithName("getPet")
            .WithTags("Pets")
            .Produces<Pet>(200, "application/json");
        // ...
        return group;
    }
}
```

The result types have the same shape as in the [C# Controllers Generator](CSharp%20Controllers%20Generator).

## Implementing an API

Derive from the generated base class, register it as the base type in the service collection, and map the routes:

```csharp
public sealed class PetsApi : PetsApiBase
{
    public override Task<GetPetResult> GetPetAsync(string id, CancellationToken cancellationToken) =>
        Task.FromResult(GetPetResult.Ok(new Pet { Id = id, Name = "Rex" }));
}

builder.Services.AddSingleton<PetsApiBase, PetsApi>();
app.MapPetsApi();
```

`MapPetsApi` returns the `RouteGroupBuilder`, so you can add authorization or filters to all routes of the tag.

## Strict mode

In strict mode a handler gets the parameters of the operation, typed from the specification (optional ones are nullable), and returns the result type of its endpoint. It can only produce the responses the specification documents: the result type has no case for anything else. A `default` or range response allows any status code of its range. An exception that a handler throws is not handled by the generated code, so the framework answers with 500. A request that cannot be decoded is answered with a 4xx status before the handler is called.

## Limitations

- Only `strict` mode exists, and it is the only value of `mode`.
- Routes return `IResult`, so the typed `Results<...>` of minimal APIs is not used.
- A response with several content types is written as the content type the factory is given (the first declared one by default). There is no `Accept` negotiation.
- Multipart files are passed to the handler as `IFormFile` and `IFormFileCollection`.
- Polymorphic `oneOf` schemas without a discriminator are not decoded into the matching variant, see the [C# Models Generator](CSharp%20Models%20Generator).

The `CSharpControllersGenerator` class is available in the [`@goast/csharp`](https://www.npmjs.com/package/@goast/csharp) NPM package.

## Purpose

The `CSharpControllersGenerator` writes the server side of an API as ASP.NET Core MVC controllers. For each tag of the specification it generates an abstract `<Tag>ControllerBase` with one action per operation, and for each operation a result type. The actions bind the path, query, header and cookie parameters and the body, call an abstract `<Operation>Async` method, and turn the result it returns into the response. You only write the business logic, by deriving from the controller base and implementing the handler methods. Use it when you are building an ASP.NET Core service with controllers that has to serve an API described by an OpenAPI document. The generator depends on the [C# Models Generator](CSharp%20Models%20Generator), which provides the types of the request and response bodies, so that generator has to run before this one. See [Generation Pipeline](Generation%20Pipeline) for how the generators are chained.

## Usage

```typescript
import { OpenApiGenerator } from '@goast/core';
import { CSharpControllersGenerator, CSharpModelsGenerator } from '@goast/csharp';

async function main() {
  await new OpenApiGenerator({ outputDir: '.api' })
    .useType(CSharpModelsGenerator)
    .useType(CSharpControllersGenerator)
    .parseAndGenerateFromDir('.openapi');
}

main();
```

## Input

The `CSharpControllersGenerator` requires the following input data:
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

### `CSharpControllersGenerator` configuration

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| namespaceSuffix | `string \| ((service: ApiService \| null) => string)` | `'.Controllers'` | The suffix appended to `rootNamespace` to get the namespace of the generated code. A function receives the service (or `null`) and returns the suffix. |
| controllersDir | `string` | `'Controllers'` | The directory (relative to `outputDir`) the generated files are written to. |
| mode | `'strict'` | `'strict'` | How responses are treated. Only `strict` exists today: a handler returns the generated result type of its endpoint and can only produce documented responses. |
| basePath | `string \| RegExp \| ((basePath: string, service: ApiService) => string)` | `undefined` | The base path every route of a service is placed under. By default it is the path of the first server URL of the API description. A string replaces it, a regular expression picks the first match in it, and a function computes it. |
| pathModifier | `RegExp \| ((path: string, endpoint: ApiEndpoint) => string)` | `undefined` | Changes the path of an operation before it becomes a route. A regular expression is matched against the path, and a function receives the path and the endpoint and returns the new path. |

## Output

The `CSharpControllersGenerator` writes the following C# files to `{outputDir}/{controllersDir}`, in the namespace `{rootNamespace}{namespaceSuffix}` (`OpenApi.Generated.Controllers` by default):
- One `{Tag}ControllerBase.cs` for each tag, such as `PetsControllerBase.cs`. It holds the abstract controller with one action and one abstract handler method per operation.
- One `{Operation}Result.cs` for each operation, such as `GetPetResult.cs`. It holds the strict result type of the operation.
- The helper types the actions use: `ApiActionResult`, `ApiRequestSupport`, `ApiResponseSupport`, `ApiJsonSupport` and `ApiRequestException`. They are the same for every API.

The result type of an operation has one factory per documented response (`200`, `404`, `2XX`, `default`). Factories of a range or `default` response take the status code as an argument, declared response headers become arguments, and a response with several content types takes the content type. The controller turns the result into the response with an exhaustive `switch`.

Excerpt of the generated code for the operation `getPet` of the kitchen-sink integration test (abridged):

```csharp
// GetPetResult.cs
public abstract record GetPetResult
{
    private GetPetResult() { }

    public static GetPetResult Ok(Pet body) => new OkResponse(body);

    public sealed record OkResponse(Pet Body) : GetPetResult;
}

// PetsControllerBase.cs
[ApiController]
public abstract class PetsControllerBase : ControllerBase
{
    [HttpGet("pets/{id}")]
    [ProducesResponseType(typeof(Pet), 200, "application/json")]
    public async Task<IActionResult> GetPet([FromRoute(Name = "id")] string id, CancellationToken cancellationToken)
    {
        // ... decode the parameters
        var result = await GetPetAsync(idValue, cancellationToken);

        return result switch
        {
            GetPetResult.OkResponse response => new ApiActionResult(200, "application/json", response.Body),
            _ => throw new InvalidOperationException("The result is not one of the documented responses.")
        };
    }

    protected abstract Task<GetPetResult> GetPetAsync(string id, CancellationToken cancellationToken);
}
```

## Implementing a controller

Derive from the generated base and implement the handler methods. Controllers are discovered like any other MVC controller:

```csharp
public sealed class PetsController : PetsControllerBase
{
    protected override Task<GetPetResult> GetPetAsync(string id, CancellationToken cancellationToken) =>
        Task.FromResult(GetPetResult.Ok(new Pet { Id = id, Name = "Rex" }));
}
```

## Strict mode

In strict mode a handler gets the parameters of the operation, typed from the specification (optional ones are nullable), and returns the result type of its endpoint. It never touches framework types, and it can only produce the responses the specification documents: the result type has no case for anything else. A `default` or range response allows any status code of its range. An exception that a handler throws is not handled by the generated code, so the framework answers with 500. A request that cannot be decoded (a missing required parameter, a body that is not valid) is answered with a 4xx status by the generated code before the handler is called.

## Limitations

- Only `strict` mode exists.
- A response with several content types is written as the content type the factory is given (the first declared one by default). There is no `Accept` negotiation.
- Authorization is not configured by the generated code.
- Multipart files are passed to the handler as `IFormFile` and `IFormFileCollection`.
- Polymorphic `oneOf` schemas without a discriminator are not decoded into the matching variant, see the [C# Models Generator](CSharp%20Models%20Generator).

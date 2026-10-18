The `CSharpFastEndpointsGenerator` class is available in the [`@goast/csharp`](https://www.npmjs.com/package/@goast/csharp) NPM package.

## Purpose

The `CSharpFastEndpointsGenerator` writes the server side of an API as [FastEndpoints](https://fast-endpoints.com/) endpoints. For each operation of the specification it generates an abstract `<Operation>EndpointBase` class and a result type. The endpoint sets its verb and route, parses the path, query, header and cookie parameters and the body, calls an abstract `<Operation>Async` method, and turns the result it returns into the response. You only write the business logic, by deriving from the endpoint base and implementing the handler method. Use it when you are building a FastEndpoints service that has to serve an API described by an OpenAPI document. The generated code requires **FastEndpoints 8.3.0**. The generator depends on the [C# Models Generator](CSharp%20Models%20Generator), which provides the types of the request and response bodies, so that generator has to run before this one. See [Generation Pipeline](Generation%20Pipeline) for how the generators are chained.

## Usage

```typescript
import { OpenApiGenerator } from '@goast/core';
import { CSharpFastEndpointsGenerator, CSharpModelsGenerator } from '@goast/csharp';

async function main() {
  await new OpenApiGenerator({ outputDir: '.api' })
    .useType(CSharpModelsGenerator)
    .useType(CSharpFastEndpointsGenerator)
    .parseAndGenerateFromDir('.openapi');
}

main();
```

## Input

The `CSharpFastEndpointsGenerator` requires the following input data:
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

### `CSharpFastEndpointsGenerator` configuration

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| namespaceSuffix | `string \| ((service: ApiService \| null) => string)` | `'.FastEndpoints'` | The suffix appended to `rootNamespace` to get the namespace of the generated code. A function receives the service (or `null`) and returns the suffix. |
| fastEndpointsDir | `string` | `'FastEndpoints'` | The directory (relative to `outputDir`) the generated files are written to. |
| mode | `'strict'` | `'strict'` | How responses are treated. Only `strict` exists today: a handler returns the generated result type of its endpoint and can only produce documented responses. |
| basePath | `string \| RegExp \| ((basePath: string, service: ApiService) => string)` | `undefined` | The base path every route of a service is placed under. By default it is the path of the first server URL of the API description. A string replaces it, a regular expression picks the first match in it, and a function computes it. |
| pathModifier | `RegExp \| ((path: string, endpoint: ApiEndpoint) => string)` | `undefined` | Changes the path of an operation before it becomes a route. A regular expression is matched against the path, and a function receives the path and the endpoint and returns the new path. |

## Output

The `CSharpFastEndpointsGenerator` writes the following C# files to `{outputDir}/{fastEndpointsDir}`, in the namespace `{rootNamespace}{namespaceSuffix}` (`OpenApi.Generated.FastEndpoints` by default):
- One `{Operation}EndpointBase.cs` for each operation, such as `GetPetEndpointBase.cs`. It holds the abstract endpoint with the abstract handler method.
- One `{Operation}Result.cs` for each operation, such as `GetPetResult.cs`. It holds the strict result type of the operation, in the same shape as in the [C# Controllers Generator](CSharp%20Controllers%20Generator).
- The helper types the endpoints use: `ApiEndpointSupport`, `ApiEndpointResponse`, `ApiRequestSupport`, `ApiResponseSupport`, `ApiJsonSupport` and `ApiRequestException`. They are the same for every API.

There is no request DTO. An endpoint derives from `EndpointWithoutRequest`, and the generated `ApiEndpointSupport` reads everything from the `HttpRequest`, so FastEndpoints' own binding and validation never run and the wire behavior matches the other server generators. The handler is named `<Operation>Async`, because `ExecuteAsync` is already used by FastEndpoints.

Excerpt of the generated code for the operation `getPet` of the kitchen-sink integration test (abridged):

```csharp
public abstract class GetPetEndpointBase : EndpointWithoutRequest
{
    public sealed override void Configure()
    {
        Verbs(Http.GET);
        Routes("pets/{id}");
        DontAutoSendResponse();
        ConfigureEndpoint();
    }

    protected virtual void ConfigureEndpoint() { }

    public sealed override async Task HandleAsync(CancellationToken cancellationToken)
    {
        // ... parse the parameters from HttpContext.Request
        var result = await GetPetAsync(idValue, cancellationToken);

        await (result switch
        {
            GetPetResult.OkResponse response => new ApiEndpointResponse(200, "application/json", response.Body),
            _ => throw new InvalidOperationException("The result is not one of the documented responses.")
        }).WriteAsync(HttpContext.Response, cancellationToken);
    }

    protected abstract Task<GetPetResult> GetPetAsync(string id, CancellationToken cancellationToken);
}
```

## Implementing an endpoint

Derive from the generated base and implement the handler method. Use `ConfigureEndpoint` to configure the endpoint further after the verb and route are set, for example authorization, summary or tags:

```csharp
public sealed class GetPetEndpoint : GetPetEndpointBase
{
    protected override Task<GetPetResult> GetPetAsync(string id, CancellationToken cancellationToken) =>
        Task.FromResult(GetPetResult.Ok(new Pet { Id = id, Name = "Rex" }));
}
```

## Strict mode

In strict mode a handler gets the parameters of the operation, typed from the specification (optional ones are nullable), and returns the result type of its endpoint. It can only produce the responses the specification documents: the result type has no case for anything else. A `default` or range response allows any status code of its range. An exception that a handler throws is not handled by the generated code, so the framework answers with 500. A request that cannot be decoded is answered with a 4xx status before the handler is called.

## Limitations

- Only `strict` mode exists.
- Authorization is not configured by the generated code. Use `ConfigureEndpoint`.
- FastEndpoints' request binding and validation are not used, because the generated code parses the request itself.
- A response with several content types is written as the content type the factory is given (the first declared one by default). There is no `Accept` negotiation.
- Multipart files are passed to the handler as `IFormFile` and `IFormFileCollection`.
- Requires FastEndpoints 8.3.0.

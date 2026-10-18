The `CSharpHttpClientsGenerator` class is available in the [`@goast/csharp`](https://www.npmjs.com/package/@goast/csharp) NPM package.

## Purpose

The `CSharpHttpClientsGenerator` writes the client side of an API in C#, on `HttpClient`. For each tag of the specification it generates an `I<Tag>Client` interface and a `<Tag>Client` class with one method per operation. A method takes the parameters and the body of its operation, encodes them as the specification describes (path, query, header and cookie parameters with their style and explode rules, and JSON, form, multipart, text and binary bodies), sends the request, and returns the decoded body of the success response. A response that is not a success throws a typed exception that carries the status and the body. An `Add<Tag>Client` extension method registers the client with `IHttpClientFactory`. Use it when a .NET program has to call an API described by an OpenAPI document. The generator depends on the [C# Models Generator](CSharp%20Models%20Generator), which provides the types of the request and response bodies, so that generator has to run before this one. See [Generation Pipeline](Generation%20Pipeline) for how the generators are chained.

## Usage

```typescript
import { OpenApiGenerator } from '@goast/core';
import { CSharpHttpClientsGenerator, CSharpModelsGenerator } from '@goast/csharp';

async function main() {
  await new OpenApiGenerator({ outputDir: '.api' })
    .useType(CSharpModelsGenerator)
    .useType(CSharpHttpClientsGenerator)
    .parseAndGenerateFromDir('.openapi');
}

main();
```

## Input

The `CSharpHttpClientsGenerator` requires the following input data:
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

### `CSharpHttpClientsGenerator` configuration

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| namespaceSuffix | `string` | `'.Clients'` | The suffix appended to `rootNamespace` to get the namespace of the generated clients. |
| clientsDir | `string` | `'Clients'` | The directory (relative to `outputDir`) the client files are written to. |
| mode | `'strict'` | `'strict'` | How errors are surfaced. Only `strict` exists today: the first success (2xx) response defines the return type, every other status throws an `ApiException`, and documented error responses throw a typed subclass. |
| basePath | `string \| RegExp \| ((basePath: string, service: ApiService) => string)` | The first server URL of the API description, if it is an absolute `http(s)` URL without variables | The default `HttpClient.BaseAddress` that the generated `Add<Tag>Client` applies before the `configure` callback runs. A string replaces it, a regular expression picks the first match in it, and a function computes it. |
| pathModifier | `RegExp \| ((path: string, endpoint: ApiEndpoint) => string)` | `undefined` | Changes the path of an operation before it is sent. A regular expression is matched against the path, and a function receives the path and the endpoint and returns the new path. |

## Output

The `CSharpHttpClientsGenerator` writes the following C# files to `{outputDir}/{clientsDir}`, in the namespace `{rootNamespace}{namespaceSuffix}` (`OpenApi.Generated.Clients` by default):
- For each tag, `I{Tag}Client.cs` with the interface, `{Tag}Client.cs` with the class, and `{Tag}ClientServiceCollectionExtensions.cs` with the `Add{Tag}Client` registration. With the tag `Pets` these are `IPetsClient.cs`, `PetsClient.cs` and `PetsClientServiceCollectionExtensions.cs`.
- `ApiException.cs`, the base exception of every failed request.
- For each documented error response of an operation, an exception class such as `GetWidgetNotFoundException.cs`. The name is the operation, the status (`NotFound`, `BadRequest`, ...) and `Exception`. A `default` response gives `GetWidgetDefaultException`, and a range gives one class for the range.
- `ApiFile.cs`, the type of file parameters in multipart bodies, and `ApiRuntime.cs`, the helpers that encode requests and read responses. They are the same for every API.

An operation tagged with several tags is generated into several clients, but its exception types are written once.

Excerpt of the generated code for the tag `Pets` of the kitchen-sink integration test (abridged):

```csharp
public interface IPetsClient
{
    /// <exception cref="ApiException">The server responded with a status code that is not a success (2xx) status code.</exception>
    Task<Pet> GetPetAsync(string id, CancellationToken cancellationToken = default);

    Task DeletePetAsync(string id, CancellationToken cancellationToken = default);
    // ...
}

public async Task<Pet> GetPetAsync(string id, CancellationToken cancellationToken = default)
{
    var __path = $"/pets/{ApiRuntime.EncodePath("id", id)}";
    using var __request = new HttpRequestMessage(HttpMethod.Get, ApiRuntime.BuildUri(_httpClient, __path, null));
    ApiRuntime.SetAccept(__request, "application/json");

    using var __response = await _httpClient.SendAsync(__request, cancellationToken).ConfigureAwait(false);

    if (!__response.IsSuccessStatusCode)
    {
        // ... read the body and throw ApiException
    }

    return await ApiRuntime.ReadJsonAsync<Pet>(__response, false, cancellationToken).ConfigureAwait(false);
}
```

## Using a client

Register the client and let dependency injection provide the interface. The `configure` callback sets up the `HttpClient`, for example its `BaseAddress`; the method returns the `IHttpClientBuilder`, so handlers and policies can be added:

```csharp
services.AddPetsClient(http => http.BaseAddress = new Uri("https://api.example.com/v1/"));

// later, with an IPetsClient injected:
var pet = await petsClient.GetPetAsync("42", cancellationToken);
```

## Strict mode

- **Return value:** the first success (2xx) response of the operation defines the return type: `Task<T>` with the deserialized body, or `Task` if the response has no body. Other 2xx responses are treated as success too.
- **`ApiException`:** every response whose status is not a success (2xx) status throws an `ApiException`, whether the operation documents it or not. It has `StatusCode`, `ResponseHeaders` and `ResponseBody` (the body as text).
- **Typed exceptions:** for every documented error response the client throws a `sealed` subclass of `ApiException`, such as `GetWidgetNotFoundException`, with a `Body` property of the deserialized body (`null` if the response has none or it could not be read). Catch the base class to handle every failed status:

```csharp
try
{
    var widget = await widgets.GetWidgetAsync(id, cancellationToken);
}
catch (GetWidgetNotFoundException e)
{
    Console.WriteLine(e.Body?.Message);
}
catch (ApiException e)
{
    Console.WriteLine($"{e.StatusCode}: {e.ResponseBody}");
}
```

- **Transport errors:** anything that is not an HTTP status (an unreachable host, a connection reset, a timeout, a cancellation) is never wrapped. It surfaces as whatever `HttpClient` throws, such as `HttpRequestException` or `TaskCanceledException`.

## Limitations

- Only `strict` mode exists.
- JSON uses one shared set of `JsonSerializerOptions` (web defaults, string enums) that is part of the generated runtime.
- File parameters of multipart bodies use the generated `ApiFile` type.
- Polymorphic `oneOf` schemas without a discriminator are not decoded into the matching variant, see the [C# Models Generator](CSharp%20Models%20Generator).

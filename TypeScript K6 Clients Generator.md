The `TypeScriptK6ClientsGenerator` class is available in the [`@goast/typescript`](https://www.npmjs.com/package/@goast/typescript) NPM package. It generates clients for the [k6](https://k6.io) load-testing tool, one per API service (tag), together with the response model types of their endpoints.

## Purpose

The `TypeScriptK6ClientsGenerator` writes one client per API service (tag) for the [k6](https://k6.io) load-testing tool, together with a response type per endpoint that is typed by status code. Use it to write load-test scripts that call your API. The generated clients import `k6/http`, which exists only inside the k6 runtime, so they cannot be used in application code or in tests that run under Node.js. For application code, use the [Fetch Clients Generator](TypeScript%20Fetch%20Clients%20Generator) or the [Angular Services Generator](TypeScript%20Angular%20Services%20Generator) instead.

The response types reference the schema types written by the [Models Generator](TypeScript%20Models%20Generator), so that generator must run before this one.

## Input

The `TypeScriptK6ClientsGenerator` requires the following input data:
- The `typescript.models` output of the [`TypeScriptModelsGenerator`](TypeScript%20Models%20Generator), keyed by schema ID. The clients use it to reference the request and response model types. The models generator must run before this generator.
- The API services and endpoints of the parsed API data.

## Configuration

### Common generator configuration

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| outputDir | `string` | `'generated'` | The directory where the generated files should be saved. |
| clearOutputDir | `boolean` | `true` | Whether to empty the output directory before generation starts. This applies to the whole generator run, not only to the files of this generator. |
| existingFileBehavior | `'override' \| 'skip' \| 'error' \| 'count'` | `'error'` | What happens when a generated TypeScript file already exists. `'override'` overwrites it, `'error'` throws, `'skip'` keeps the existing file and `'count'` writes to the next free name, such as `file_1.ts`. |
| indent | `IndentOptions` | `{ type: 'spaces', count: 2 }` | The type of indentation to use. |
| newLine | `string` | `os.EOL` | The string to use for new lines. |

### Common TypeScript generator configuration

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| importModuleTransformer | `ImportModuleTransformer` | `'omit-extension'` | The transformer to use for transforming import module paths. |
| fileNameCasing | `ExtendedStringCasing` | `'kebab'` | The casing to use for file names. |
| typeNameCasing | `ExtendedStringCasing` | `'pascal'` | The casing to use for type names. |
| functionNameCasing | `ExtendedStringCasing` | `'camel'` | The casing to use for function names. |
| propertyNameCasing | `ExtendedStringCasing` | `'camel'` | The casing to use for property names. |
| enumValueNameCasing | `ExtendedStringCasing` | `'pascal'` | The casing to use for enum value names. |
| constantNameCasing | `ExtendedStringCasing` | `{ casing: 'snake', wordCasing: 'all-upper' }` | The casing to use for constant names. |
| genericParamNameCasing | `ExtendedStringCasing` | `{ casing: 'pascal', prefix: 'T' }` | The casing to use for generic parameter names. |
| paramNameCasing | `ExtendedStringCasing` | `'camel'` | The casing to use for parameter names. |
| preferUnknown | `boolean` | `true` | Whether to prefer `unknown` over `any`. |
| useSingleQuotes | `boolean` | `true` | Whether to use single quotes for strings. |
| includeSourceInDocs | `boolean` | `false` | Whether to include the source OpenAPI document path in the generated documentation comments. |

### `TypeScriptK6ClientsGenerator` configuration

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| language | `'javascript' \| 'typescript'` | `'javascript'` | The language of the generated clients. With `'javascript'`, the clients are `.js` files that are typed with JSDoc. With `'typescript'`, they are `.ts` files. The response models are always `.ts` files. |
| strictResponseTypes | `boolean` | `true` | Whether to use strict response types. If enabled, only the status codes defined in the OpenAPI specification or in `defaultStatusCodeResponseTypes` are included. If disabled, a response may also be a generic `Response` with any `HttpStatusCode` that is not listed for the endpoint, and `http-status-code.ts` is generated in the utils directory. |
| defaultStatusCodeResponseTypes | `Record<number, { parser: 'text' \| 'json'; type: ... } \| null>` | `{ 401: null, 403: null, 500: null }` | The response types of status codes that are not defined by an endpoint itself. A status code that an endpoint defines takes precedence. A `null` value means the response has no body type (`never`). `type` is a TypeScript type, or a function that receives the API schemas and returns the schema to use. `parser` is part of the entry, but the default implementation does not read it. |
| possibleStatusCodes | `number[]` | A fixed list of HTTP status codes from 100 to 511 | The status codes that a response can have when `strictResponseTypes` is disabled. They form the `HttpStatusCode` union in `http-status-code.ts`. See the source for the full list. |
| clientFileNameCasing | `ExtendedStringCasing` (nullable) | `{ casing: 'kebab', suffix: '-client' }` | The casing of the client file names. If nullish, the `fileNameCasing` is used. |
| responseModelFileNameCasing | `ExtendedStringCasing` (nullable) | `{ casing: 'kebab', suffix: '-responses' }` | The casing of the response model file names. If nullish, the `fileNameCasing` is used. |
| clientNameCasing | `ExtendedStringCasing` (nullable) | `{ casing: 'pascal', suffix: 'Client' }` | The casing of the client class names. If nullish, the `typeNameCasing` is used. |
| clientDir | `string` | `'clients'` | The directory where the clients should be saved. The path is relative to the output directory. |
| responseModelsDir | `string` | `'models/responses'` | The directory where the response models should be saved. The path is relative to the output directory. |
| clientsIndexFile | `string` (nullable) | `'clients.js'` | The path to the index file where all clients should be exported. The path is relative to the output directory. Its extension is changed to `.ts` when `language` is `'typescript'`. If nullish, no index file will be generated. |
| responseModelsIndexFile | `string` (nullable) | `'responses.ts'` | The path to the index file where all response models should be exported. The path is relative to the output directory. If nullish, no index file will be generated. |
| utilsDir | `string` | `'utils'` | The directory where the utilities should be saved. The path is relative to the output directory. |
| async | `boolean` | `true` | Whether to generate clients that call the async API of k6 (`buildAsync`). If disabled, the methods are synchronous and call `build`. |

## Output

The `TypeScriptK6ClientsGenerator` generates the following TypeScript files:
- One client file for each client (tag) that is placed in the `{outputDir}/{clientDir}` directory. The file name is the service name in the `fileNameCasing` with the `-client` suffix, for example `pets-client.js`.
- One response model file for each client (tag) that is placed in the `{outputDir}/{responseModelsDir}` directory. It declares one response model type per endpoint. The file name has the `-responses` suffix, for example `pets-responses.ts`.
- The request builder, copied to `{outputDir}/{utilsDir}/request-builder.js` (or `request-builder.ts` when `language` is `'typescript'`).
- (if `strictResponseTypes` is disabled) The `HttpStatusCode` type in `{outputDir}/{utilsDir}/http-status-code.ts`.
- (optional) An index file that exports all clients at `{outputDir}/{clientsIndexFile}`.
- (optional) An index file that exports all response model types at `{outputDir}/{responseModelsIndexFile}`.

The response model types look like this (the `pets-responses.ts` file of the `Pets` service, generated with the default configuration):

```typescript
import { JSONValue } from 'k6';
import { Response } from 'k6/http';

import type { Pet } from '../pet';

type GetPetStatusCodes =
  | (200)
  | (401)
  | (403)
  | (500);
/**
 * Response model for operation getPet
 */
export type GetPetApiResponse<TStatus extends GetPetStatusCodes = GetPetStatusCodes> = (
    | ((Omit<Response, 'json'>) & ({
          status: 200;
          json(): Pet;
          json(selector: string): JSONValue;
        }))
    | ((Omit<Response, 'json'>) & ({
          status: 401;
          json(): never;
          json(selector: string): JSONValue;
        }))
    | ((Omit<Response, 'json'>) & ({
          status: 403;
          json(): never;
          json(selector: string): JSONValue;
        }))
    | ((Omit<Response, 'json'>) & ({
          status: 500;
          json(): never;
          json(selector: string): JSONValue;
        }))) & ({
      status: TStatus;
    });
```

It also provides the following data that can be used by subsequent generators:
- `typescript.k6Clients`: A record that maps the service id (`ApiService['id']`) to the following information about the generated client:
    - `component`: The name of the client class.
    - `filePath`: The path to the file where the client class was saved.
    - `responseModels`: A record that maps the endpoint id (`ApiEndpoint['id']`) to the following information about the generated response model:
        - `component`: The name of the response model type.
        - `filePath`: The path to the file where the response model type was saved.
- `typescript.indexFiles.k6Clients`: The path to the index file exporting all client classes, or `null` if it is disabled.
- `typescript.indexFiles.k6ResponseModels`: The path to the index file exporting all response model types, or `null` if it is disabled.

## Extensibility

To extend the functionality of the `TypeScriptK6ClientsGenerator`, you have two options:

1. Create a class that extends the `DefaultTypeScriptK6ClientGenerator` class.
2. Create a class that implements the `TypeScriptK6ClientGenerator` interface.

The `TypeScriptK6ClientGenerator` generates the client and response models of one service. Its `generate` method receives a `TypeScriptK6ClientGeneratorContext`, which includes the `service`, and returns a `TypeScriptK6ClientGeneratorOutput`.

You can use the custom implementation in two ways:

1. Initialize an instance of the `TypeScriptK6ClientsGenerator` with the custom class directly.
2. Create a new class that extends the `TypeScriptK6ClientsGenerator` and pass the custom implementation to its constructor.

These approaches allow you to customize and enhance the behavior of the `TypeScriptK6ClientsGenerator` to meet your specific requirements.

### Examples

#### Create a custom generator by extending the `DefaultTypeScriptK6ClientGenerator` class
```typescript
import { DefaultTypeScriptK6ClientGenerator } from '@goast/typescript';

class CustomTypeScriptK6ClientGenerator extends DefaultTypeScriptK6ClientGenerator {
  // Implement custom methods and method overrides here
}
```

#### Create a custom generator by implementing the `TypeScriptK6ClientGenerator` interface
```typescript
import {
  TypeScriptK6ClientGenerator,
  TypeScriptK6ClientGeneratorContext,
  TypeScriptK6ClientGeneratorOutput
} from '@goast/typescript';

class CustomTypeScriptK6ClientGenerator implements TypeScriptK6ClientGenerator {
  public generate(ctx: TypeScriptK6ClientGeneratorContext): TypeScriptK6ClientGeneratorOutput {
    // Implement custom generation logic here
    throw new Error('Not implemented');
  }
}
```

#### Use the custom generator directly
```typescript
import { Factory, OpenApiGenerator } from '@goast/core';
import { TypeScriptK6ClientsGenerator } from '@goast/typescript';

new OpenApiGenerator({ outputDir: 'out' })
  .useValue(new TypeScriptK6ClientsGenerator(Factory.fromType(CustomTypeScriptK6ClientGenerator)))
  .parseAndGenerateFromDir('.openapi');
```

#### Use the custom generator by extending the `TypeScriptK6ClientsGenerator` class
```typescript
import { Factory, OpenApiGenerator } from '@goast/core';
import { TypeScriptK6ClientsGenerator } from '@goast/typescript';

class CustomTypeScriptK6ClientsGenerator extends TypeScriptK6ClientsGenerator {
  constructor() {
    super(Factory.fromType(CustomTypeScriptK6ClientGenerator));
  }

  // Implement custom methods and method overrides here
}

new OpenApiGenerator({ outputDir: 'out' })
  .useType(CustomTypeScriptK6ClientsGenerator)
  .parseAndGenerateFromDir('.openapi');
```

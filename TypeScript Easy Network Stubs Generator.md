The `TypeScriptEasyNetworkStubsGenerator` class is available in the [`@goast/typescript`](https://www.npmjs.com/package/@goast/typescript) NPM package.

## Purpose

The `TypeScriptEasyNetworkStubsGenerator` writes one stub class per API service (tag), built on the `easy-network-stub` package. Each stub class has a `stub_*` method for each endpoint to fake its responses, and it can record the requests it receives. Use it in tests of code that calls the API, so that those tests can run without a real server. The test project needs the `easy-network-stub` package installed.

The stubs fake the API and do not call it, so they are not a replacement for a client in application code. Use the [Fetch Clients Generator](TypeScript%20Fetch%20Clients%20Generator) or the [Angular Services Generator](TypeScript%20Angular%20Services%20Generator) for that, and the [K6 Clients Generator](TypeScript%20K6%20Clients%20Generator) for load tests. Like the client generators, this one reads its types from the [Models Generator](TypeScript%20Models%20Generator), so run that generator ahead of it in the pipeline.

## Input

The `TypeScriptEasyNetworkStubsGenerator` requires the following input data:
- Same data structure as the output of the [`TypeScriptModelsGenerator`](TypeScript%20Models%20Generator).

## Configuration

### Common generator configuration

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| outputDir | `string` | (inherited) | The directory where the generated files should be saved. |
| clearOutputDir | 'boolean' | (inherited) | No effect on this generator. |
| indent | `IndentOptions` | 2 spaces | The type of indentation to use. |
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
| constantNameCasing | `ExtendedStringCasing` | Upper snake case | The casing to use for constant names. |
| genericParamNameCasing | `ExtendedStringCasing` | Pascal case with `T` prefix | The casing to use for generic parameter names. |
| paramNameCasing | `ExtendedStringCasing` | `'camel'` | The casing to use for parameter names. |
| preferUnknown | `boolean` | `true` | Whether to prefer `unknown` over `any`. |
| useSingleQuotes | `boolean` | `true` | Whether to use single quotes for strings. |

### `TypeScriptEasyNetworkStubsGenerator` configuration

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| domainName | `string` (nullable) | `undefined` | The domain name of the API. Used as a prefix for exported components (e.g. `ApiStubs`). |
| defaultStatusCodeResponseTypes | `Record<number, >` | Status codes 401, 403 and 500 with `never` response | The default response types for status codes that are not defined in the OpenAPI specification. |
| stubsDir | `string` | `'stubs'` | The directory where the stubs should be saved. The path is relative to the output directory. |
| stubFileNameCasing | `ExtendedStringCasing` (nullable) | Kebab case with ".stubs" suffix | The casing of the stub file names. If nullish, the `fileNameCasing` is used. |
| stubsIndexFile | `string` (nullable) | `'stubs.ts'` | The path to the index file where all stubs should be exported. The path is relative to the output directory. If nullish, no index file will be generated. |
| utilsDir | `string` | `'utils'` | The directory where the utilies should be saved. The path is relative to the output directory. |

## Output

The `TypeScriptEasyNetworkStubsGenerator` generates the following TypeScript files:
- One file for each service (tag) that includes stubs for that service which is placed in the `{outputDir}/{stubsDir}` directory.
- Utility files that are placed in the `{outputDir}/{utilsDir}` directory.
- (optional) An index file that exports all stubs at `{outputDir}/{stubsIndexFile}`.

It also provides the following data that can be used by subsequent generators:
- `typescript.stubs`: A record that maps the service id (`ApiService['id']`) to the following information about the generated stubs:
    - `component`: The name of the stub class.
    - `filePath`: The path to the file where the class was saved.
- `typescript.indexFiles.stubs`: The path to the index file exporting all stub classes that were generated.

## Extensibility

To extend the functionality of the `TypeScriptEasyNetworkStubsGenerator`, you have two options:

1. Create a class that extends the `DefaultTypeScriptEasyNetworkStubGenerator` class.
2. Create a class that implements the `TypeScriptEasyNetworkStubGenerator` interface.

You can use the custom implementation in two ways:

1. Initialize an instance of the `TypeScriptEasyNetworkStubsGenerator` with the custom class directly.
2. Create a new class that extends the `TypeScriptEasyNetworkStubsGenerator` and pass the custom implementation to its constructor.

These approaches allow you to customize and enhance the behavior of the `TypeScriptEasyNetworkStubsGenerator` to meet your specific requirements.

### Examples

#### Create a custom generator by extending the `DefaultTypeScriptEasyNetworkStubGenerator` class
```typescript
import { DefaultTypeScriptEasyNetworkStubGenerator } from '@goast/typescript';

class CustomTypeScriptEasyNetworkStubGenerator extends DefaultTypeScriptEasyNetworkStubGenerator {
  // Implement custom methods and method overrides here
}
```

#### Create a custom generator by implementing the `TypeScriptEasyNetworkStubsGenerator` interface
```typescript
import {
  TypeScriptComponentOutput,
  TypeScriptEasyNetworkStubGenerator,
  TypeScriptEasyNetworkStubGeneratorContext
} from '@goast/typescript';

class CustomTypeScriptEasyNetworkStubGenerator implements TypeScriptEasyNetworkStubGenerator {
  public generate(ctx: TypeScriptEasyNetworkStubGeneratorContext): TypeScriptComponentOutput {
    // Implement custom generation logic here
  }
}
```

#### Use the custom generator directly
```typescript
import { Factory, OpenApiGenerator } from '@goast/core';
import { TypeScriptEasyNetworkStubsGenerator } from '@goast/typescript';

new OpenApiGenerator({ outputDir: 'out' })
  .useValue(new TypeScriptEasyNetworkStubsGenerator(Factory.fromType(CustomTypeScriptEasyNetworkStubGenerator)))
  .parseAndGenerateFromDir('.openapi');
```

#### Use the custom generator by extending the `TypeScriptEasyNetworkStubsGenerator` class
```typescript
import { Factory, OpenApiGenerator } from '@goast/core';
import { TypeScriptEasyNetworkStubsGenerator } from '@goast/typescript';

class CustomTypeScriptEasyNetworkStubsGenerator extends TypeScriptEasyNetworkStubsGenerator {
  constructor() {
    super(Factory.fromType(CustomTypeScriptEasyNetworkStubGenerator));
  }
  
  // Implement custom methods and method overrides here
}

new OpenApiGenerator({ outputDir: 'out' })
  .useType(CustomTypeScriptEasyNetworkStubsGenerator)
  .parseAndGenerateFromDir('.openapi');
```

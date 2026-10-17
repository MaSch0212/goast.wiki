The `TypeScriptModelsGenerator` class is available in the [`@goast/typescript`](https://www.npmjs.com/package/@goast/typescript) NPM package.

## Purpose

The `TypeScriptModelsGenerator` writes a TypeScript file for each schema in the specification, containing the types, interfaces and enums that describe the request and response bodies of the API. It generates no client code, so its output is type declarations only, and enums only if you choose `prefer-enum`. Use it when your code already makes the HTTP calls, or uses a client from another tool, and you only need the data types.

The [Fetch Clients](TypeScript%20Fetch%20Clients%20Generator), [Angular Services](TypeScript%20Angular%20Services%20Generator), [Easy Network Stubs](TypeScript%20Easy%20Network%20Stubs%20Generator) and [K6 Clients](TypeScript%20K6%20Clients%20Generator) generators all reference the types that this generator writes instead of declaring their own. Run this generator ahead of any of them in the pipeline.

## Input

The `TypeScriptModelsGenerator` does not use any input data.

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

### `TypeScriptModelsGenerator` configuration

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| enumGeneration | `'union' \| 'prefer-enum'` | `'union'` | Determines how to generate enums.<ul><li>**`'union'`**: Generate enums as union types.<li>**`'prefer-enum'`**: Generate enums as `enum` if possible, otherwise as union types.</ul> |
| immutableTypes | `boolean` | `false` | Whether to generate immutable types. |
| inlineUnnamedSchemas | `boolean` | `true` | Whether to inline unnamed schemas. If `false`, unnamed schemas will be generated as separate types. |
| modelsDir | `string` | `'models'` | The directory where the models should be saved. The path is relative to the output directory. |
| modelFileNameCasing | `ExtendedStringCasing` (nullable) | `undefined` | The casing of the model file names. If nullish, the `fileNameCasing` is used. |
| typeDeclaration | `'type' \| 'prefer-interface'` | `'type'` | Determines how to declare types.<ul><li>**`'type'`**: Always declare types as `type`.<li>**`'prefer-interface'`**: Prefer `interface` over `type` if possible.</ul> |
| modelsIndexFile | `string` (nullable) | `'models.ts'` | The path to the index file where all models should be exported. The path is relative to the output directory. If nullish, no index file will be generated. |

## Output

The `TypeScriptModelsGenerator` generates the following TypeScript files:
- One file for each schema that is placed in the `{outputDir}/{modelsDir}` directory.
- (optional) An index file that exports all models at `{outputDir}/{indexFile}`.

It also provides the following data that can be used by subsequent generators:
- `typescript.models`: A record that maps the schema id (`ApiSchema['id']`) to the following information about the generated model:
    - `component`: The name of the component (type, interface, ...) that was generated or the type declaration if unnamed schema.
    - `filePath?`: The path to the file where the model was saved if it was saved in a file.
    - `imports`: A list of imports that are required to use the model.
    - `additionalExports?`: A list of additional components that were exported in the file.
- `typescript.indexFiles.models`: The path to the index file that was generated.

## Extensibility

To extend the functionality of the `TypeScriptModelsGenerator`, you have two options:

1. Create a class that extends the `DefaultTypeScriptModelGenerator` class.
2. Create a class that implements the `TypeScriptModelGenerator` interface.

You can use the custom implementation in two ways:

1. Initialize an instance of the `TypeScriptModelsGenerator` with the custom class directly.
2. Create a new class that extends the `TypeScriptModelsGenerator` and pass the custom implementation to its constructor.

These approaches allow you to customize and enhance the behavior of the `TypeScriptModelsGenerator` to meet your specific requirements.

### Examples

#### Create a custom generator by extending the `DefaultTypeScriptModelGenerator` class
```typescript
import { DefaultTypeScriptModelGenerator } from '@goast/typescript';

class CustomTypeScriptModelGenerator extends DefaultTypeScriptModelGenerator {
  // Implement custom methods and method overrides here
}
```

#### Create a custom generator by implementing the `TypeScriptModelsGenerator` interface
```typescript
import {
  TypeScriptComponentOutput,
  TypeScriptModelGenerator,
  TypeScriptModelGeneratorContext
} from '@goast/typescript';

class CustomTypeScriptModelGenerator implements TypeScriptModelGenerator {
  public generate(ctx: TypeScriptModelGeneratorContext): TypeScriptComponentOutput {
    // Implement custom generation logic here
  }
}
```

#### Use the custom generator directly
```typescript
import { Factory, OpenApiGenerator } from '@goast/core';
import { TypeScriptModelsGenerator } from '@goast/typescript';

new OpenApiGenerator({ outputDir: 'out' })
  .useValue(new TypeScriptModelsGenerator(Factory.fromType(CustomTypeScriptModelGenerator)))
  .parseAndGenerateFromDir('.openapi');
```

#### Use the custom generator by extending the `TypeScriptModelsGenerator` class
```typescript
import { Factory, OpenApiGenerator } from '@goast/core';
import { TypeScriptModelsGenerator } from '@goast/typescript';

class CustomTypeScriptModelsGenerator extends TypeScriptModelsGenerator {
  constructor() {
    super(Factory.fromType(CustomTypeScriptModelGenerator));
  }
  
  // Implement custom methods and method overrides here
}

new OpenApiGenerator({ outputDir: 'out' })
  .useType(CustomTypeScriptModelsGenerator)
  .parseAndGenerateFromDir('.openapi');
```

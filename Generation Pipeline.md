A generation run takes one or more OpenAPI specification files and turns them into output files, such as TypeScript models or Kotlin controllers. Every run goes through the same four stages, as described in the [README](https://github.com/MaSch0212/goast/blob/main/README.md):

1. **Parse** the specification files. JSON and YAML are supported, for OpenAPI 2.0, 3.0 and 3.1, and several files can be combined in one run.
2. **Resolve `$ref`s**, including local and HTTP/HTTPS references.
3. **Transform** everything into the common model, so that later steps do not depend on the input version or format. See [The API Model](The%20API%20Model).
4. **Generate** the output by running a pipeline of providers. This is the stage you control.

Stages 1 to 3 are handled by the parser. `parseAndGenerate` runs them and then passes the resulting data to the pipeline. The rest of this page is about stage 4.

## The generator pipeline

`OpenApiGenerator` is the entry point. You add providers to it, and each provider produces a part of the output:

```typescript
import { OpenApiGenerator } from '@goast/core';
import { TypeScriptModelsGenerator } from '@goast/typescript';

async function main() {
  const generator = new OpenApiGenerator()
    // Add a generator using a class
    .useType(TypeScriptModelsGenerator)
    // Add a generator using a function
    .useFn((ctx, cfg) => {
      // Do the generation
      return {}; // Return information about the generated files so it can be used by other generators
    })
    // Add a generator using an object implementing `OpenApiGenerationProvider`
    .useValue({ generate: (ctx, cfg) => ({}) });

  // Generate for one or more OpenAPI specification files
  await generator.parseAndGenerate('path/to/openapi.json', 'path/to/another/openapi.yaml');
}

main();
```

Each `use*` method returns a new generator whose type includes what the provider returns. The compiler uses this to check that every provider receives the input it declares. A provider that needs data no earlier provider produces is a type error.

Providers run in the order they were added. A run does the following:

1. Prepares the output directory. If `clearOutputDir` is enabled (the default), the directory is emptied. Otherwise it is only created if it is missing. A `outputDir` set in a provider's per-generator configuration gets the same treatment for that directory.
2. Starts with an empty `input` object.
3. Calls each provider in turn with a context of `{ data, input, config }`. `data` is the parsed and transformed API data, `input` is the merged output of the providers that ran before, and `config` is the generator configuration.
4. Merges the provider's return value into `input`. A provider can return `undefined` if it has no output to share.
5. Returns the final `input`.

`parseAndGenerateFromDir` works the same way. It only picks up `.json`, `.yaml` and `.yml` files, and it does not descend into subdirectories unless you pass `recursive`.

## Providers

There are three ways to add a provider. They differ only in how the provider is written, not in what it can do.

| Method | Takes | Use it when |
| --- | --- | --- |
| `useType(Type, config?)` | A class with a constructor that takes no arguments and has a `generate` method. | The provider is a class, such as one of the built-in generators or a subclass of them. A new instance is created each time the generator runs. |
| `useFn(fn, config?)` | A function `(context, config) => output`. | The step is small and self-contained, for example a single file or a post-processing step. |
| `useValue(value, config?)` | An object with a `generate` method. | You already have an instance, such as a generator created with custom options. The same instance is used on every run. |

## Passing data between generators

Each provider's return value is merged into `input`, which the following providers receive as `ctx.input`. This is how a generator can reuse what an earlier one produced. For example, a services generator needs to know which TypeScript type each schema was generated as. The models generator publishes that information:

- `typescript.models`: a record keyed by schema ID (`ApiSchema['id']`), describing the model that was generated for each schema.
- `typescript.indexFiles.models`: the path of the models index file, if one was generated.
- `kotlin.models`: the equivalent for the Kotlin models generator, also keyed by schema ID.

A services generator then reads the model for a schema from its input:

```typescript
const model = ctx.input.typescript.models[schema.id];
```

Keep these rules in mind when you return output:

- Objects are merged key by key, recursively. Two providers can each add their own keys under `typescript` without overwriting each other.
- For any other value, a later provider overwrites an earlier one with the same key.
- Arrays are merged index by index rather than appended. A provider that returns an array can therefore overwrite entries from an earlier provider. Prefer records keyed by ID, as the built-in generators do.

## Configuration

Configuration has two levels:

- **Global configuration** is passed to the constructor, `new OpenApiGenerator(config)`. It is a `Partial<OpenApiGeneratorConfig>` that is merged over `defaultOpenApiGeneratorConfig`.
- **Per-generator configuration** is the second argument of `useType`, `useFn` and `useValue`. It applies to that provider only.

For providers built on the base classes described below, the final configuration is built in this order, where later entries win:

1. The global configuration.
2. The provider's own defaults. Each language package defines these.
3. The per-generator configuration you pass for that provider.

This means a language package's defaults override the global value of an option. For example, the Kotlin generators use four spaces of indentation by default, even when the global `indent` is left at two. To change it, pass `indent` in the per-generator configuration.

The common options of the generator are:

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `outputDir` | `string` | `'generated'` | The directory where the generated files are saved. |
| `clearOutputDir` | `boolean` | `true` | Whether to empty the output directory before the run. Set it to `false` to keep existing files. |
| `existingFileBehavior` | `'override' \| 'skip' \| 'error' \| 'count'` | `'error'` | What to do when a file to be written already exists. `'error'` stops the run, so two schemas that map to the same file cannot overwrite each other silently. |
| `indent` | `IndentOptions` | `{ type: 'spaces', count: 2 }` | The indentation used in generated code. The TypeScript generators keep this default. The Kotlin generators use four spaces. |
| `newLine` | `string` | `os.EOL` | The line separator used in generated files. |

The default of `clearOutputDir` is `true`, so a run deletes everything in `outputDir` before it writes. Point `outputDir` at a directory that only contains generated code. Files written through `writeGeneratedFile`, which the built-in file builders use, follow `existingFileBehavior`. If you set `clearOutputDir` to `false`, prefer `'override'` over `'count'`. Otherwise every run adds another numbered copy of each file.

Options are passed per generator like this:

```typescript
new OpenApiGenerator({ outputDir: 'out' })
  .useType(TypeScriptModelsGenerator, { modelsDir: 'entities' });
```

## Writing your own generator

You have three ways to write a provider, from smallest to most control:

1. **A function or object** for `useFn` and `useValue`. It receives the context and returns its output. This is enough for simple steps.
2. **A subclass of `OpenApiGenerationProviderBase`**. You implement `buildContext`, which creates the provider's context, and `onGenerate`, which returns the output. Inside `buildContext`, call `this.getProviderContext(context, config, defaults)` to get the merged configuration.
3. **A subclass of one of the per-item base classes**. These loop over the parsed data for you and cache the result for each item.

| Base class | Produces one result per | Methods to implement |
| --- | --- | --- |
| `OpenApiSchemasGenerationProviderBase` | schema (`ctx.data.schemas`) | `initResult`, `generateSchema`, `addSchemaResult` |
| `OpenApiEndpointsGenerationProviderBase` | endpoint (`ctx.data.endpoints`) | `initResult`, `generateEndpoint`, `addEndpointResult` |
| `OpenApiServicesGenerationProviderBase` | service (`ctx.data.services`) | `initResult`, `generateService`, `addServiceResult` |

`initResult` creates the output object that the run returns. `generateX` produces the result for one item. `addXResult` puts that result into the output. Each base class also has an optional `generateAdditionalFiles` hook that runs after all items have been processed, which is a good place to write an index file. The schema base class also reuses the result of a schema that is a `$ref` to another schema.

The following provider collects a prefixed name for each schema:

```typescript
import {
  type ApiSchema,
  type DefaultGenerationProviderConfig,
  type OpenApiGeneratorContext,
  type OpenApiGeneratorInput,
  OpenApiSchemasGenerationProviderBase,
  type OpenApiSchemasGenerationProviderContext,
} from '@goast/core';

type NameConfig = { prefix: string };
type NameOutput = { names: string[] };
type NameResult = { name: string };
type Context = OpenApiSchemasGenerationProviderContext<OpenApiGeneratorInput, NameOutput, NameConfig, NameResult>;

const defaultNameConfig: DefaultGenerationProviderConfig<NameConfig> = { prefix: 'Api' };

export class SchemaNamesGenerator extends OpenApiSchemasGenerationProviderBase<
  OpenApiGeneratorInput,
  NameOutput,
  NameConfig,
  NameResult,
  Context
> {
  protected override buildContext(
    context: OpenApiGeneratorContext<OpenApiGeneratorInput>,
    config?: Partial<NameConfig>,
  ): Context {
    return this.getProviderContext(context, config, defaultNameConfig);
  }

  protected override initResult(): NameOutput {
    return { names: [] };
  }

  protected override generateSchema(ctx: Context, schema: ApiSchema): NameResult {
    return { name: `${ctx.config.prefix}${schema.name}` };
  }

  protected override addSchemaResult(ctx: Context, schema: ApiSchema, result: NameResult): void {
    ctx.output.names.push(result.name);
  }
}
```

It is used like any built-in generator:

```typescript
new OpenApiGenerator().useType(SchemaNamesGenerator, { prefix: 'I' });
```

## See also

- [Generators](Generators)
- [The AST](The%20AST)
- [The API Model](The%20API%20Model)

gOAst does not assemble source code from string templates. A generator builds a tree of typed nodes, such as a class that holds properties and methods, and the tree writes itself into a source builder. This page explains how the nodes are built and written, how references become `import` statements, and how to write a node of your own.

The base class is `AstNode` in `packages/core/src/ast/node.ts`. Each language package adds its own nodes under `ast/`:

- `@goast/typescript`: `ast/nodes/` (one file per node), `ast/utils/` (write helpers) and `ast/references/` (pre-built references). The namespace is exported as `ts`.
- `@goast/kotlin`: the same layout, exported as `kt`.
- `@goast/go`: the same layout, exported as `go`.

The examples use `ts` and `kt`. Code that emits Kotlin or Go is still written in TypeScript.

## Why an AST

A string template has to get everything right by hand: the indentation of nested pieces, the blank lines between members and the `import` lines the output needs. Templates that contain other templates also have to be rendered first and re-indented.

A node tree removes most of that work:

- **Indentation and line breaks** come from the builder the node writes to. A method inside a class is indented by the class, so the method does not need to know how deep it sits.
- **Imports** come from the references in the tree. The file builder collects them while the nodes are written and puts the `import` statements above the code. A generator never writes an `import` line.
- **Composition** is direct. A class receives its members as values, and each member writes itself.
- **Injection points** let a caller add text to one part of a node's output without a new node type. See [Injection points](#injection-points).

## Anatomy of a node

### How a node writes itself

Every node extends `AstNode`. A subclass implements only `onWrite`. The public `write` method, which is in `node.ts`, runs three steps:

```typescript
public write(builder: TBuilder): void {
  // 1. The node is pushed onto the builder's history stack.
  builder.append(this.inject.before);
  this.onWrite(builder); // 2. The node renders its own output.
  builder.append(this.inject.after);
  // 3. The node is popped from the history stack again.
}
```

The history stack lets a node find its parent while it is written. `getParentNode(builder)` returns the node one level up, which the TypeScript nodes use to render differently inside an object literal (see [Composing nodes](#composing-nodes)).

`TsNode` in `@goast/typescript` and `KtNode` in `@goast/kotlin` add nothing beyond fixing the builder type. A concrete node is therefore an `onWrite` method plus a set of public properties.

### Worked example: `TsClass`

`packages/typescript/src/ast/nodes/class.ts` is the model for the other nodes. Its doc comments describe every property and the order in which the parts are written.

The class has one public property per part of the declaration:

| Property | Type | Written as |
| --- | --- | --- |
| `doc` | `TsDoc \| null` | The doc comment above the class. Descriptions of generic parameters are merged in as `@template` tags. |
| `decorators` | `TsDecorator[]` | One decorator per line above the declaration. |
| `export` | `boolean` | The `export` keyword. Default `false`. |
| `abstract` | `boolean` | The `abstract` keyword, placed after `export`. Default `false`. |
| `name` | `string` | The class name, written verbatim. |
| `generics` | `(TsGenericParameter \| BasicAppendValue)[]` | The type parameters in angle brackets. |
| `extends` | `TsReference \| BasicAppendValue \| null` | The base class. |
| `implements` | `(TsReference \| BasicAppendValue)[]` | The interfaces, comma-separated. |
| `members` | `Member[]` | The class body, in the given order. |

The constructor copies the options and applies defaults, for example `this.members = options.members?.filter(notNullish) ?? [];`. The `onWrite` method then writes the parts in declaration order. Its shape is:

```typescript
protected override onWrite(builder: TBuilder): void {
  builder.append(this.inject.beforeDoc);
  tsDoc.write(builder, tsDoc.get(this.doc, { generics: this.generics }));
  builder.append(this.inject.afterDoc);

  // Decorators, modifiers, name, generics, extends and implements follow the same pattern.

  builder.append('class ');
  builder.append(this.inject.beforeName, this.name, this.inject.afterName);

  // ...

  builder.parenthesize(
    '{}',
    (b) => {
      b.append(this.inject.beforeMembers);
      writeTsMembers(b, this.members);
      b.append(this.inject.afterMembers);
    },
    { multiline: this.members.length > 0 },
  );
  builder.appendLine();
}
```

The factory `createClass` calls the constructor with the name and the options. `tsClass` is that function with the `write` helper attached, through `Object.assign(createClass, { write: writeTsNodes })`.

The doc comment on `tsClass` shows the result of a fully populated call:

```typescript
ts.class('X', {
  decorators: [ts.decorator('decorator')],
  export: true,
  abstract: true,
  generics: ['T', 'U'],
  extends: ts.reference('Y'),
  implements: [ts.reference('Z')],
  members: [ts.property('x'), ts.constructor(), ts.method('y')],
});
// Emits:
// @decorator
// export abstract class X<T, U> extends Y implements Z {
//   x;
//
//   constructor() {}
//
//   y();
// }
```

The blank lines follow a rule in `write-ts-members.ts`. A property, or a method without a body, that has no doc comment and no decorators is "compact", and compact members are written on consecutive lines. Every other member is set off by blank lines. That is why `x;` and `y();` sit tight while the constructor has a blank line on each side.

## Factories

Each node has a factory whose name is the node name with the package prefix in lower camel case: `TsClass` has the factory `tsClass`, and `KtClass` has `ktClass`. The packages export these factories as namespaces, so user code writes `ts.class(...)` and `kt.class(...)`. Inside the package sources the factories keep their full names.

The two packages mirror each other. Most nodes have a counterpart with the same name:

| Node | TypeScript (`ts.`) | Kotlin (`kt.`) | Go (`go.`) |
| --- | --- | --- | --- |
| Class | `class` | `class` | `struct` |
| Interface | `interface` | `interface` | `interface` |
| Property | `property` | `property` | `field` |
| Function or method | `method` | `function` | `function`, or `method` for a method of a type |
| Constructor | `constructor` | `constructor` | none |
| Reference | `reference` | `reference` | `reference` |
| Doc comment | `doc` | `doc` | `doc` |
| Decorator or annotation | `decorator` | `annotation` | none, struct tags are the `tag` option of `field` |
| Parameter | `parameter` | `parameter` | `parameter` |
| Enum | `enum` | `enum` | none, a type declaration with `const` |
| Object literal | `object` | `object` | none |

Both namespaces also export `Node`, `refs`, `toNode` and `getBuilderOptions`. Kotlin additionally exports `writeNode` and `writeNodes`. Go has no classes, enums, decorators or object literals, so the `go` namespace exports `Node`, `refs`, `render`, `writeNode` and `writeNodes` instead, and a type declaration with its constants is written with `go.typeDeclaration` and `go.const`.

Every factory carries a `.write(builder, nodes)` helper. It accepts one node, an array of nodes or nullish entries. Nullish entries are skipped, and the rest are written one after another with nothing between them, so line breaks must come from the nodes themselves:

```typescript
ts.class.write(builder, [ts.class('A'), ts.class('B')]);
// class A {}
// class B {}
```

Some factories have sub-factories. `ts.property.getter()` and `ts.property.setter()` create accessors, and `kt.parameter.class(...)` creates a Kotlin primary constructor parameter. `ts.reference` and `kt.reference` have factories of their own, covered in [References and imports](#references-and-imports).

## Composing nodes

Nodes take nodes wherever a value is expected. Class members are properties, methods and constructors. Method parameters, return types and decorator arguments are nodes too. The doc comment on `tsMethod` shows this:

```typescript
ts.method('x', { parameters: [ts.parameter('y'), ts.parameter('z')], returnType: 'number', body: 'return 42;' });
// Emits:
// x(y, z): number {
//   return 42;
// }
```

Nested inside a class, the body picks up the class's indentation:

```typescript
const counter = ts.class('Counter', {
  export: true,
  members: [
    ts.property('count', { type: 'number', value: '0' }),
    ts.method('increment', {
      parameters: [ts.parameter('by')],
      returnType: 'void',
      body: 'this.count += by;',
    }),
  ],
});
// export class Counter {
//   count: number = 0;
//
//   increment(by): void {
//     this.count += by;
//   }
// }
```

Kotlin nests the same way. The doc comment of `ktClass` shows a data class with a primary constructor, a property and an annotation.

Two rules apply to values that are not nodes:

- **A plain string is written as it is.** `ts.class('X', { extends: 'Y' })` emits `class X extends Y {}`. The string is not a reference, so it adds no import. Use `ts.reference` when the name needs an import.
- **`toNode` turns data into literal nodes.** `ts.toNode('x')` returns a string literal node, which is written as `'x'` with the builder's quote style. Objects become object literals and arrays become tuples. `kt.toNode` converts strings to Kotlin string literals, and objects and arrays to Kotlin calls.

A node can also look at the node around it. A property in an object literal writes `x,` where a class property writes `x;`, because it asks its parent with `getParentNode`:

```typescript
ts.object({ members: [ts.property('x'), ts.property('y')] });
// {
//   x,
//   y,
// }
```

## References and imports

A reference names a type or value and, optionally, the module that exports it. Writing the reference adds the import to the file, so the generator never writes one by hand. This is the most useful part of the AST.

### TypeScript

`tsReference(name, moduleNameOrfilePath, options)` takes:

- `name`, written verbatim. When a module is set, the same name is imported from it.
- `moduleNameOrfilePath`: a module name such as `'rxjs'`, a file path ending in `.ts`, `.js` or `.json`, or `null` for a local name.
- `options.generics`, `options.importType` (`'import'`, `'type-import'` or `'js-doc'`) and `options.inject`.

The reference test shows the basic case:

```typescript
const builder = new TypeScriptFileBuilder();
builder.append(ts.reference('X', 'module'));
// toString(false) returns:
// import { X } from 'module';
// X
```

When the reference is written to a `TypeScriptFileBuilder`, it calls `builder.addImport(name, module, { type })`. The builder keeps the names per module and writes one statement per module above the content. Module imports come before file imports, separated by a blank line. A reference that is never written adds no import.

A file path is turned into a relative import from the builder's own file path. The doc comment on `TypeScriptFileBuilder` shows the result:

```typescript
const builder = new TypeScriptFileBuilder('/out/services/user.ts');
builder.append(ts.reference('User', '/out/models/user.ts'));
// import { User } from '../models/user';
```

The models generator refers to models in other files this way.

The pre-built references live in `ast/references/`. They are reached through `ts.refs`: the general ones, such as `string` and `omit`, are on `ts.refs` itself, and the library tables, such as `rxjs`, are nested under their own names:

```typescript
ts.refs.string();                                           // string
ts.refs.rxjs.observable();                                  // Observable, adds import { Observable } from 'rxjs'
ts.refs.omit([ts.reference('User'), ts.string('password')]); // Omit<User, 'password'>
```

`ts.reference.factory(name, module)` creates a reusable function for one name and module, as the `rxjs` table does. `ts.reference.genericFactory<N>(name, module)` does the same for a generic type, and takes the generic arguments as its first parameter. Its `.infer()` gives the bare name without them.

### Kotlin

`ktReference(name, packageName, options)` works the same way, with `kt.reference` as the factory. Its options are `generics`, `nullable`, `classReference` and `subReference`:

`KotlinFileBuilder.addImport` ignores references to the builder's own package. It collects the rest and writes them as `import` lines between the `package` line and the code. Imports are sorted by their full path, and `kotlin.`, `java.` and `javax.` imports come after the others.

```typescript
const builder = new KotlinFileBuilder('com.example.pets');
builder.append(
  kt.class('PetDto', {
    annotations: [kt.annotation(kt.refs.jackson.jsonProperty(), ['"id"'])],
  }),
);
```

```kotlin
package com.example.pets

import com.fasterxml.jackson.annotation.JsonProperty

@JsonProperty("id")
class PetDto
```

Imports for some packages are never written. The default `globalImports` list in `config.ts` is:

- `kotlin.*`, `kotlin.annotation.*`, `kotlin.collections.*`, `kotlin.comparisons.*`, `kotlin.io.*`, `kotlin.ranges.*`, `kotlin.sequences.*`, `kotlin.text.*`, `kotlin.jvm.*`
- `java.lang.*`

So `kt.refs.string()` emits `String`, and `kt.refs.list([kt.refs.string()])` emits `List<String>`, with no import for either. The `kotlin.*` entry covers only that package, not its subpackages. `kt.refs.jackson.jsonProperty()` is not in the list and is imported.

The file builder always uses this default list. `KotlinFileBuilder` creates its import collection with default options, so the `globalImports` setting of the generator configuration does not change what it writes.

`ktReference.import(builder, references)` adds the imports of several references without writing them. Both `ts.Reference` and `kt.Reference` have a static `registerAddImportHandler`, which lets a builder class other than the file builder handle imports.

### Go

`goReference(name, importPath, options)` works the same way, with `go.reference` as the factory. Its options are `packageName`, for a package whose declared name differs from the last segment of its path, and `typeArguments`. A reference without an import path is a builtin, such as `go.refs.string()`, which emits `string` and adds no import.

`GoFileBuilder.addImport` returns no name for the builder's own import path, so references to the package the file belongs to are written without a qualifier. Any other package is imported, and the reference is written with the name of the package, so `go.reference('Unmarshal', 'encoding/json')` emits `json.Unmarshal` and adds `import "encoding/json"`. If two packages share a name, the later one gets a counter (`rand2`). The builtins of `go.refs` follow the same rules, and `go.refs.time.time()` emits `time.Time` with its import.

Go nodes write their imports into a `GoFileBuilder`, which takes the package name and its import path as its first two constructor arguments, followed by the generator options.

## Injection points

Every node has an `inject` property. It holds the values that are appended around the node or around one of its parts:

- `before` and `after` wrap the whole node, in every node.
- A node declares further names in its `Injects` type. For each name `X` it accepts `beforeX` and `afterX`.

Values are append values, so they can be strings, builder functions or arrays. The injections are placed exactly where `onWrite` appends them.

The names of `TsClass` come from its `Injects` type in `class.ts`:

| Name | What it wraps |
| --- | --- |
| `Doc` | The doc comment. |
| `Decorators` | The decorators. |
| `Modifiers` | `export` and `abstract`, with their trailing spaces. |
| `Name` | The class name. |
| `Generics` | The type parameters. |
| `Extends` | The base class, after the `extends` keyword. |
| `Implements` | The interface list, after the `implements` keyword. |
| `Body` | The braces, with `beforeBody` before `{` and `afterBody` after `}`. |
| `Members` | The members, inside the braces. |

The `inject` test for `TsClass` shows where each marker lands. One line of its expected output is:

```
║ads║║bm║export abstract ║am║class ║bn║X║an║║bg║<T, U>║ag║ extends ║be║Y║ae║ implements ║bi║Z║ai║ ║bb║{
```

A caller passes injections through the factory options. This example follows the placement in `onWrite`:

```typescript
const node = ts.class('X', {
  extends: 'Y',
  inject: { beforeExtends: '/* base */ ', afterExtends: ' /* end */' },
});
// class X extends /* base */ Y /* end */ {}
```

The `before` and `after` values are the simplest way to put text around a node. The reference test uses them:

```typescript
ts.reference('X', null, { generics: ['T', 'U'], inject: { before: '║b║', after: '║a║' } });
// ║b║X<T, U>║a║
```

Kotlin nodes use the same mechanism. `KtClass` declares `Doc`, `Annotations`, `Modifiers`, `Name`, `Generics`, `PrimaryConstructor`, `InheritList`, `Body` and `Members`.

A subclass uses injections in the same way. It adds names to its `TInjects` type and writes `this.inject.beforeX` and `this.inject.afterX` in its `onWrite`, as `TsClass` does. The custom node below works this way.

## Writing a custom node

A custom TypeScript node extends `ts.Node`, which is the exported `TsNode`. The node declares its own injection name, `text`, and writes its output in `onWrite`:

```typescript
import type { SourceBuilder } from '@goast/core';
import { ts } from '@goast/typescript';

type CommentOptions<TBuilder extends SourceBuilder, TInjects extends string = never> = {
  text: string;
  inject?: ts.Node<TBuilder, TInjects | 'text'>['inject'];
};

class TsLineComment<TBuilder extends SourceBuilder, TInjects extends string = never> extends ts.Node<
  TBuilder,
  TInjects | 'text'
> {
  public text: string;

  constructor(options: CommentOptions<TBuilder, TInjects>) {
    super(options);
    this.text = options.text;
  }

  protected override onWrite(builder: TBuilder): void {
    builder.append('// ', this.inject.beforeText, this.text, this.inject.afterText);
    builder.appendLine();
  }
}

const builder = new TypeScriptFileBuilder();
builder.append(new TsLineComment<TypeScriptFileBuilder>({ text: 'generated' }));
```

The builder writes this as:

```text
// generated
```

The constructor passes the options to `super`, which reads `inject` and nothing else, and `onWrite` is the only part that produces output. A `TypeScriptFileBuilder` calls `write` on every TypeScript node it receives, so the node can be appended directly. Kotlin nodes follow the same pattern on `kt.Node`. Keep the data in properties and the rendering in `onWrite`, and leave imports to references.

## See also

- [Source Builders](Source%20Builders): the builder that nodes write into, and its append methods.
- [Generation Pipeline](Generation%20Pipeline): where the generators that build nodes run.
- [The API Model](The%20API%20Model): the data that generators read before they build nodes.

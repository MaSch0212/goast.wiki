Generators do not build their output by concatenating strings. They append values to a builder, and the builder handles indentation, line endings and blank lines. This page covers the two base classes, how values are appended, and the helpers you will use most.

The examples pass `newLine: '\n'` so that their output does not depend on the host. In a real generator, the line ending comes from the generator configuration.

## Why builders

Generator output is nested: a class contains methods, a method contains parameters, and a parameter list can span several lines. A builder keeps that structure out of your string code:

- **Indentation** is a property of the builder. `indent` adds one level, and every line written inside it gets the prefix.
- **Line breaks** are written as `\n`. `toString()` converts them to the configured `newLine`.
- **Blank lines** are tracked, so `ensurePreviousLineEmpty` adds one only when it is missing.

```typescript
import { SourceBuilder } from '@goast/core';

const sb = new SourceBuilder({ newLine: '\n' });
sb.append('export interface User ');
sb.parenthesize('{}', (b) => {
  b.forEach(['id', 'name'], (b, prop) => b.appendLine(`${prop}: string;`));
}, { multiline: true });

sb.toString();
// => "export interface User {\n  id: string;\n  name: string;\n}"
```

## StringBuilder

`StringBuilder` is the base class. It holds a string and offers the methods that all builders share. `SourceBuilder` extends it.

```typescript
import { StringBuilder } from '@goast/core';

new StringBuilder({ newLine: '\n' }).append('a', 1, null, 'b').toString();
// => 'a1b'

StringBuilder.build((b) => {
  b.appendLine('hello');
  b.append('world');
}, { newLine: '\r\n--' });
// => 'hello\r\n--world'
```

- `new StringBuilder(options?)` creates an empty builder. `StringBuilder.fromString(str, options?)` creates one that already contains `str`.
- `StringBuilder.build(buildAction, options?)` appends `buildAction` to a new builder and returns the resulting string.
- `append(...values)` appends each value and returns the builder, so calls can be chained. Strings are appended as they are, numbers and booleans as their `toString()` result, `null` and `undefined` are ignored, arrays are flattened, and a build function is called with the builder.
- `appendLine(...values)` appends the values followed by a `\n`. Called without values, it appends only the line break.
- `prepend(...values)` and `prependLine(...values)` insert at the beginning instead of the end.
- `toString()` returns the content, and `clear()` empties it.

```typescript
new StringBuilder({ newLine: '\n' }).appendLine('hello', 'world').toString();
// => 'helloworld\n'
```

### Options

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `newLine` | `string` | `os.EOL` | The string that replaces every line break in `toString()`. |

`os.EOL` is `\n` on Linux and macOS and `\r\n` on Windows. Write `\n` in your code. Every `\r\n` or `\n` in the content is replaced when `toString()` runs.

```typescript
new StringBuilder({ newLine: '\r\n' }).append('a\nb').toString();
// => 'a\r\nb'
```

## SourceBuilder

`SourceBuilder` adds indentation, blank-line management, blocks, loops and conditions. It is the class generators write with, and everything above works on it too.

### Indentation

`SourceBuilderOptions` adds `indent`, an `IndentOptions` value: `{ type: 'tabs' }` or `{ type: 'spaces', count }`. The default is two spaces. The TypeScript generators use that default. The Kotlin generators set four spaces in `defaultKotlinGeneratorConfig`.

`indent(value)` appends `value` one level deeper. `indentIf(condition, value)` does so only when the condition holds.

```typescript
new SourceBuilder({ newLine: '\n' })
  .append('line1', '\n')
  .indent((b) => b.append('line2', '\n'))
  .append('line3', '\n')
  .toString();
// => 'line1\n  line2\nline3\n'

new SourceBuilder({ newLine: '\n', indent: { type: 'tabs' } })
  .appendLine('class A {')
  .indent((b) => b.appendLine('x();'))
  .append('}')
  .toString();
// => 'class A {\n\tx();\n}'
```

Indentation has three further rules. Blank lines stay empty. If the current line already has text, only the following lines are indented. Trailing spaces before a line break are removed.

```typescript
new SourceBuilder({ newLine: '\n' }).indent('a\n\nb\n').toString();
// => '  a\n\n  b\n'
```

### Blank lines

| Member | Effect |
| --- | --- |
| `ensurePreviousLineEmpty()` | Makes the current line and the one before it empty, adding line breaks only as needed. |
| `ensureCurrentLineEmpty()` | Ends the current line if it contains text. |
| `pretendPreviousLineEmpty()`, `pretendCurrentLineEmpty()` | Change the builder's bookkeeping so that these lines count as empty. Nothing is written. |
| `isCurrentLineEmpty` | Getter. `true` if the current line is empty or contains only whitespace. |

```typescript
new SourceBuilder({ newLine: '\n' }).append('line1', '\n', 'line2').ensurePreviousLineEmpty().toString();
// => 'line1\nline2\n\n'

new SourceBuilder({ newLine: '\n' }).append('line1', '\n', 'line2', '\n', '\n').ensurePreviousLineEmpty().toString();
// => 'line1\nline2\n\n'

const sb = new SourceBuilder({ newLine: '\n' });
sb.isCurrentLineEmpty; // => true
sb.append('a').isCurrentLineEmpty; // => false
```

### Blocks

`parenthesize(brackets, value, options?)` writes an opening bracket, then `value` indented one level, then the closing bracket. `brackets` is `'()'`, `'[]'`, `'{}'`, `'<>'`, or a `[open, close]` tuple.

| Option | Default | Effect |
| --- | --- | --- |
| `multiline` | `false` | Adds a line break after the opening bracket and before the closing bracket. |
| `indent` | `true` | `false` writes the content without indentation. |
| `pretendEmpty` | `true` | Treats the current and previous line as empty before the content. |

```typescript
new SourceBuilder({ newLine: '\n' }).parenthesize('{}', (b) => b.append('stuff'), { multiline: true }).toString();
// => '{\n  stuff\n}'
```

`pretendEmpty` matters when the content asks for a blank line at its start:

```typescript
const block = (b: SourceBuilder) => b.ensurePreviousLineEmpty().append('stuff');

new SourceBuilder({ newLine: '\n' }).parenthesize('()', block, { multiline: true }).toString();
// => '(\n  stuff\n)'

new SourceBuilder({ newLine: '\n' }).parenthesize('()', block, { multiline: true, pretendEmpty: false }).toString();
// => '(\n\n  stuff\n)'
```

`parenthesizeIf(condition, brackets, value, options?)` writes the brackets only when the condition holds. Otherwise it writes the value without them, indented only if `options.indent` is set.

```typescript
new SourceBuilder({ newLine: '\n' }).parenthesizeIf(false, '()', 'x').toString();
// => 'x'

new SourceBuilder({ newLine: '\n' }).parenthesizeIf(false, '()', 'x', { indent: true }).toString();
// => '  x'
```

### Loops

`forEach(items, builderFn, options?)` calls `builderFn(builder, item, index)` for each item.

The `condition` option is checked per item, and skipped items still count toward `index`. A `separator` is a string or a callback `(builder, previousItem, nextItem, previousIndex, nextIndex)`, and it is written only between two items that were written.

```typescript
new SourceBuilder({ newLine: '\n' })
  .forEach(['a', 'b', 'c'], (b, item) => b.append(`item: ${item}`), {
    condition: (item) => item === 'a' || item === 'c',
    separator: ', ',
  })
  .toString();
// => 'item: a, item: c'
```

`forEachIf(condition, items, builderFn, options?)` runs the loop only when the condition holds. `appendSeparated(items, separator)` is a shorthand for a `forEach` over append values with a string separator. `appendSeparatedIf` is its conditional form.

```typescript
new SourceBuilder({ newLine: '\n' }).appendSeparated(['a', 'b', 'c'], ', ').toString();
// => 'a, b, c'

new SourceBuilder({ newLine: '\n' }).appendSeparated(['a', null, 'c'], ', ').toString();
// => 'a, , c'
```

An item that appends nothing still gets its separator, as the `null` above shows. To drop nullish items, use an append value group instead (see below).

### Conditions

The `*If` methods take a `Condition`, which is either a boolean or a function without arguments that returns one. The other conditional members are `appendLineIf`, `prependIf`, `prependLineIf`, `indentIf`, `parenthesizeIf`, `forEachIf` and `appendSeparatedIf`. `if(condition, then, otherwise?)` chooses between two build functions.

```typescript
new SourceBuilder({ newLine: '\n' })
  .appendIf(true, 'line1', '\n')
  .appendIf(() => false, 'hidden')
  .if(false, (b) => b.append('stuff'), (b) => b.append('other stuff'))
  .toString();
// => 'line1\nother stuff'
```

`switch(value, cases, defaultContent?)` appends the content of the matching case, or the default content. With a record keyed by string or number, a case whose content is `null` or `undefined` falls back to the default. For other value types, pass an array of `{ case, value }` entries and an optional `equals` function.

```typescript
new SourceBuilder({ newLine: '\n' }).switch('b', { a: 'A', b: 'B' }, 'D').toString();
// => 'B'
```

### Prefixed lines

`appendWithLinePrefix(prefix, ...values)` writes `prefix` at the start of every line of the values. `appendLineWithLinePrefix` also ends the content with a line break. Use them for comments.

```typescript
new SourceBuilder({ newLine: '\n' })
  .appendWithLinePrefix('// ', (b) => {
    b.appendLine('foo');
    b.appendLine('bar');
  })
  .toString();
// => '// foo\n// bar\n'
```

## Appending values

Every append method takes an `AppendParam`: a single value, an array of values, or nothing. `AppendValue<TBuilder>` is the type of one value that a particular builder accepts, including the additional types of that builder. A `TypeScriptFileBuilder`, for example, also accepts TypeScript nodes.

### Append value groups

`appendValueGroup(values, separator?)` creates a group. Its values are appended one after another, with `separator` between them. Nullish values are removed when the group is created. `basicAppendValueGroup` creates the same kind of group for builders without additional types.

```typescript
import { appendValueGroup, SourceBuilder } from '@goast/core';

new SourceBuilder({ newLine: '\n' })
  .append('function f', '(', appendValueGroup(['id: number', 'name: string'], ', '), ')')
  .toString();
// => 'function f(id: number, name: string)'

new SourceBuilder({ newLine: '\n' }).append(appendValueGroup(['a', null, 'c'], ', ')).toString();
// => 'a, c'
```

Generators pass groups instead of strings that were joined in advance, for three reasons:

- A group can hold build functions and, in the language builders, nodes. A joined string holds only text.
- The builder writes each item and each separator, so indentation still applies to multi-line items.
- Nullish items are dropped before any separator is written. `appendSeparated` keeps the slot instead.

```typescript
new SourceBuilder({ newLine: '\n' })
  .indent((b) => b.append(appendValueGroup(['a', 'b'], ',\n')))
  .toString();
// => '  a,\n  b'
```

### builderTemplate

`builderTemplate` is a tagged template literal that returns a build function. Each substitution is appended as an append value, so it can be a string, a number, a build function or a group. The indentation of the template's last line is removed from all of its lines, so the template can sit at the indentation of the surrounding code. `builderTemplate.indent` does the same and also indents the result by one level.

```typescript
import { builderTemplate, SourceBuilder } from '@goast/core';

const name = 'foo';
const value = 1;

new SourceBuilder({ newLine: '\n' })
  .append(builderTemplate`
    const ${name} = ${value};
  `)
  .toString();
// => '\n  const foo = 1;\n'
```

## Language file builders

`@goast/typescript` provides `TypeScriptFileBuilder`, and `@goast/kotlin` provides `KotlinFileBuilder`. Both extend `SourceBuilder`, accept the nodes of their language besides the basic values, and collect imports while content is written. `toString()` writes the collected imports above the content, so typical generator code does not write import statements by hand. The TypeScript builder takes a file path and the Kotlin builder a package name as its first constructor argument, followed by the generator options. For how nodes are structured and written, see [The AST](The%20AST).

## See also

- [The AST](The%20AST): the nodes that the language builders write.
- [Generation Pipeline](Generation%20Pipeline): where builders are created during a generation run.

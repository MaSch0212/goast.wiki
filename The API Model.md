The API model is the layer between raw OpenAPI documents and the generators. A generator never reads a YAML file and never asks which OpenAPI version a document uses. It reads one `ApiData` object, which the transform step builds. This page explains how that object is built, what it hides, and where it still exposes the source.

## Why a common model

gOAst accepts Swagger 2.0, OpenAPI 3.0 and OpenAPI 3.1 documents, in JSON or YAML, and one run can take several of them at once. The versions differ in details that matter to a generator:

- Schemas live under `definitions` in 2.0 and under `components.schemas` in 3.x.
- A 2.0 request payload is a `body` parameter. In 3.x it is a `requestBody` object.
- A 2.0 response declares its payload schema on the response itself. In 3.x the payload is in `content`.
- 3.0 marks a nullable schema with `nullable: true`. 3.1 uses type arrays such as `["string", "null"]`.

If each generator handled every version, each one would need a branch per version. The transform step handles the differences once. Each document is read into the same types (`ApiService`, `ApiEndpoint`, `ApiSchema` and so on), and generators work only with those.

Two consequences follow:

- **The spec version is never asked for.** The transform detects the shape of each object. It does not read the `swagger` or `openapi` field. A response header, for example, is treated as a schema when it has a `type` key.
- **The model is a selection, not a copy.** Keywords the model does not carry are dropped during the transform. The [version differences](#version-differences-worth-knowing) section lists the ones that matter.

## Parsing and `$ref` resolution

`OpenApiParser` (`parse/parser.ts`) runs before the transform:

1. It loads each file or HTTP(S) URL once and caches it. Relative file names resolve against the working directory. Documents are loaded in parallel.
2. It parses the content as YAML, which also reads JSON.
3. It resolves the `$ref` values it finds and wraps each object in a `Deref<T>` proxy.
4. It passes the dereferenced documents to the collector and then to `transformOpenApi`.

A `$ref` can take three forms:

| Form | Resolved against |
| --- | --- |
| `#/components/schemas/Pet` | The document that contains the reference. |
| `other.yaml#/Thing` | The directory of the file that contains the reference. |
| `https://example.com/api.yaml#/Thing` | The absolute URL, which is downloaded. |

There are two gaps in this step. Both come from the parser code and were confirmed by running it:

- **Relative references inside a remote document do not work.** A document loaded from `http://…/api/openapi.yaml` with `$ref: 'schemas.yaml#/Thing'` is resolved as a local path and fails with `ENOENT`. Use absolute URLs in remote documents.
- **Fragments are split on dots.** The fragment is turned into a dotted path, and JSON Pointer escapes (`~0`, `~1`) are not decoded. A component named `Dotted.v2` cannot be reached. The reference is left unresolved without an error, and the schema that holds it becomes an `unknown` schema with no `$ref`.

### `Deref<T>`

A `Deref<T>` is the view that the rest of the code reads. It has the shape of the raw OpenAPI object with two changes:

- The raw `$ref` key is replaced by `$ref?: Deref<T>`, which points to the resolved target.
- Every object has `$src: DerefSource<T>`. It records the file, the position, the path from the document root and the unmodified `originalComponent`.

When an object is a reference, a property the object does not define is read from the target. A referencing schema therefore answers `type`, `properties` or `required` from the component it points to. There are two exceptions:

- **`title` is never inherited.** A referencing object without its own `title` has no title. Schema naming depends on this.
- **`$src` and `$ref` are answered by the proxy itself.**

Writes go to the proxy and never change the raw object.

```typescript
// `pet` is a Deref<OpenApiSchema> for Pet. Its `owner` property is only { $ref: '#/components/schemas/Person' }.
const owner = pet.properties?.owner;
owner.type;         // 'object', read through the proxy from Person
owner.title;        // undefined, titles are never inherited
owner.$ref?.title;  // 'Person'
owner.$src.path;    // '/components/schemas/Pet/properties/owner'
```

## The model at a glance

`transformOpenApi` runs in three passes: the documents (which create the services), then every collected schema, then every operation. Schemas are transformed first, so endpoints reuse the schema entries.

```text
ApiData
├── documents       Deref<OpenApiDocument>[]
├── services        ApiService[]          one per tag, plus implicit ones
│   └── endpoints   ApiEndpoint[]         an operation with two tags is in two services
├── endpoints       ApiEndpoint[]         every operation, once
└── schemas         ApiSchema[]           every schema reached, inline ones included

ApiEndpoint                               one method on one path
├── pathInfo        ApiPath               shared by all methods of that path
├── parameters      ApiParameter[]        target: path | query | header | cookie | body
├── requestBody     ApiRequestBody?       3.x only
│   └── content     ApiContent[]          one per media type
│       └── schema  ApiSchema?
└── responses       ApiResponse[]
    ├── headers        ApiHeader[]
    └── contentOptions ApiContent[]
        └── schema     ApiSchema?

ApiSchema                                 see Schemas
├── $ref            ApiSchema?            the target, when this schema is a reference
└── properties, items, allOf, anyOf, oneOf, ...
```

Every entry that comes from an OpenAPI object also has an `id` (gOAst's own identifier), a `$src` (its source location and the parsed object as `component`) and a `$ref` (the transformed target, if the source is a reference).

## Schemas

An `ApiSchema` is the base fields plus the fields that belong to its `kind`. Every schema reached from the documents becomes one entry in `ApiData.schemas`, including inline and nested schemas.

| Property | Type | Description |
| --- | --- | --- |
| `id` | `string` | gOAst's identifier, such as `schema-3`. See [The `id`](#the-id) below. |
| `name` | `string` | The `title` if set, otherwise a name derived from the location. See [Naming](#naming). |
| `isNameGenerated` | `boolean` | `true` if `name` was derived from the location or the id rather than from a title or a component key. |
| `kind` | `ApiSchemaKind` | Selects the kind-specific fields. |
| `description`, `deprecated` | `string \| undefined`, `boolean` | Taken from the schema. `deprecated` defaults to `false`. |
| `accessibility` | `'all' \| 'readOnly' \| 'writeOnly' \| 'none'` | From the `readOnly` and `writeOnly` flags. Both set gives `none`. |
| `nullable` | `boolean` | Set by a 3.1 `null` type member, by the `null` kind, or by 3.0 `nullable: true`. |
| `required` | `Set<string>` | The names listed by the `required` keyword. |
| `enum`, `const`, `default`, `example` | `unknown` | Values as written. The plural `examples` keyword is not read. |
| `not` | `ApiSchema \| undefined` | The transformed `not` schema. |
| `custom` | `Record<string, unknown>` | The `x-` extensions, keyed without the prefix. |
| `discriminator` | `ApiSchemaDiscriminator \| undefined` | See [Discriminators and inheritance](#discriminators-and-inheritance). |
| `inheritedSchemas` | `ApiSchema[]` | The base schemas this schema extends. Each one has a `discriminator`. |

### Kinds

`determineSchemaKind` decides the kind in this order:

1. A `oneOf` keyword gives `oneOf`.
2. `allOf` or `anyOf`, unless the type is `object` or a 3.1 type array that narrows to one non-null type, gives `object` if the schema also declares properties and `combined` otherwise.
3. A type array with two or more non-null members gives `multi-type`.
4. A scalar `type` gives that kind.
5. Anything else is decided by the `unknownTypeBehavior` option.

| Kind | Used for | Kind-specific fields |
| --- | --- | --- |
| `string`, `number`, `integer`, `boolean`, `null` | Scalar types | `type`. Strings add `pattern`, `minLength`, `maxLength`. Numbers and integers add `minimum`, `maximum`. Scalars other than `null` add `format`. |
| `array` | `type: array` | `type`, `items`, `minItems`, `maxItems`. |
| `object` | `type: object`, or untyped with properties (by default) | `type`, `properties`, `additionalProperties`. |
| `combined` | `allOf` or `anyOf` without its own properties | `allOf`, `anyOf`. |
| `oneOf` | `oneOf` | `oneOf`. |
| `multi-type` | A type array with two or more non-null members | `type` (the member names), plus the fields of every family above. |
| `unknown` | No recognised type | None. |

At runtime the transform fills in the keyword fields for every kind except `null` and `unknown`. A field can therefore be present on a schema whose kind does not list it, with `undefined` or an empty value. Narrow by `kind` before you read a kind-specific field.

**Type arrays.** In a 3.1 type array, `null` is removed and sets `nullable`. If one non-null type remains, the schema is normalized to that type. If only `null` remains, the kind is `null`.

**`unknownTypeBehavior`** is the one transform option. It decides untyped schemas:

| Value | Untyped schema becomes |
| --- | --- |
| `keep-unknown` | `unknown` |
| `object-if-properties` (default) | `object` if it declares properties, otherwise `unknown` |
| `always-object` | `object` |

### Composition

`allOf`, `anyOf` and `oneOf` are arrays of `ApiSchema`, empty when the keyword is absent. The transform keeps them as written and does not merge them. Generators that want one flat object call `resolveAnyOfAndAllOf` (`utils/schema.utils.ts`). It merges the branches of a `combined` or `object` schema into one `object` schema and returns `undefined` when that is not possible. If two branches declare the same property with conflicting kinds, the merge produces a `oneOf` schema whose id starts with `conflict-`.

### Discriminators and inheritance

`discriminator` is an `ApiSchemaDiscriminator`: `{ propertyName, mapping }`. A 2.0 discriminator is a plain string, which becomes `propertyName`. The parser resolves each 3.x `mapping` value as a reference, so every `mapping` entry is an `ApiSchema`.

| Property | Type | Description |
| --- | --- | --- |
| `propertyName` | `string` | The name of the discriminator property. |
| `mapping` | `Record<string, ApiSchema>` | The explicit mapping, plus subtypes that extend this schema through `allOf`. Subtypes are keyed by their schema name. Inline subtypes without a name are skipped. |

`inheritedSchemas` is the reverse direction. On a subtype it lists the base schemas it extends, through `allOf` or through a discriminator mapping.

The `allOf` step of the registration only checks schemas of kind `combined`. A subtype written as `allOf: [Pet]` with its own `properties` next to the `allOf` has kind `object` instead, so it is not registered. In a probe with a base `Pet` and two subtypes, `Dog` (whose properties were in a second `allOf` branch) was added to the mapping and to `inheritedSchemas`. `Cat` (with `properties` beside its `allOf`) was not.

### Circular references

A schema that is still being built is registered under its source location. A reference back to it returns the same instance. Cycles therefore end, and the model can contain real cycles.

### Naming

The `name` is chosen in this order:

1. The `title`, if set.
2. The key under `components.schemas` or `definitions`. `isNameGenerated` is `false`.
3. A name derived from the location, with `isNameGenerated` set to `true`. Examples: `Pet_owner` for the `owner` property of `Pet`, `getPet_200_Response` for the 200 response of `getPet`, and `<endpoint>_Request` for a request body.
4. The generated `id`, when nothing else applies.

A property whose schema is only a `$ref` still gets its own entry. Its name comes from its location (`Pet_owner`), not from the component it points to. To reach the named component, follow `$ref`.

### The `id`

The `id` is gOAst's own identifier. It is not in the spec. `IdGenerator` builds it from a prefix and a counter per prefix, such as `schema-1` and `schema-2`. Ids are unique within one run. They follow traversal order, so the same input gives the same ids, but an id is not a key that survives changes to the spec or to the order of the documents. To refer to a schema across runs, use its `$src` (file and path) or its `name`.

## Endpoints

An `ApiEndpoint` is one operation: one HTTP method on one path.

| Property | Type | Description |
| --- | --- | --- |
| `name` | `string` | The `operationId`. Without one, the method and path, such as `get_pets_:id`. |
| `method` | `ApiMethod` | The lowercase HTTP method. |
| `path` | `string` | The path template as written, such as `/pets/{petId}`. |
| `pathInfo` | `ApiPath` | The path entry. All methods of one path share it. |
| `parameters` | `ApiParameter[]` | Path-level and operation-level parameters, merged. |
| `requestBody` | `ApiRequestBody \| undefined` | The 3.x request body. Always `undefined` for 2.0. |
| `responses` | `ApiResponse[]` | One entry per response key. |
| `tags`, `summary`, `description`, `deprecated`, `custom` | | Taken from the operation. `custom` holds the `x-` extensions. |

An `ApiPath` holds the `path`, its own `parameters`, `summary` and `description`, and one property per method (`get`, `put`, `post`, ...) that holds the endpoint for that method.

### Parameters

An `ApiParameter` has `name`, `target`, `required`, `schema`, and the optional `description`, `deprecated`, `style`, `explode`, `allowEmptyValue` and `allowReserved`.

- **`target`** is the `in` keyword, passed through as written. The type is `path`, `query`, `header`, `cookie`, `body` or `form`, but the value is not checked at runtime.
- **Merging.** The path item's parameters come first, then the operation's. An operation parameter replaces a path-level parameter with the same `name`, whatever their `target`s are. A query `id` and a path `id` on the same path therefore collide, and the operation's one wins. This follows from the merge code. I did not run that case.
- **`required`** defaults to `false`. Path parameters are not forced to `true`.

### Request bodies and responses

`requestBody` (3.x only) has `description`, `required` and `content`. `content` holds one `ApiContent` per media type key. Each has the `type` (the media type string) and its `schema`. In 2.0, the body is a parameter with target `body`, and it stays in `parameters`.

`ApiResponse` has the following fields:

| Property | Type | Description |
| --- | --- | --- |
| `statusKey` | `string` | The response key as written: `200`, `2XX` or `default`. Use this when a generator has to emit a status. |
| `statusCode` | `number \| undefined` | `Number(statusKey) \|\| undefined`. `default`, `2XX` and `0` have no code. |
| `description` | `string \| undefined` | Taken from the response. |
| `headers` | `ApiHeader[]` | One entry per header name. An `ApiHeader` has the shape of an `ApiParameter` without `target`. |
| `contentOptions` | `ApiContent[]` | One entry per media type under `content`. Empty for 2.0 responses. |

The `responses` doc comment says the entries come in spec order. That is not always true. Responses are read from a plain JavaScript object, and integer-like keys come first in ascending order. A spec that lists `default`, then `200`, then `2XX` yields `200`, `default`, `2XX`.

### Services

Each document tag becomes an `ApiService` with the tag's `name` and `description`. An operation is added to the service of each of its tags. An operation without tags goes to a service with a generated name, such as `service-2`, which has no `$src`. A tag that no document declares also gets a service without `$src` and with no description.

### Several documents

These behaviours come from reading the transform code. I did not run them.

- **Same tag name in two documents.** Services are keyed by name. The later document's service replaces the earlier one in `services`, and the endpoints of both documents attach to it. Its `description` is the later document's.
- **Same path template in two documents.** The path entry is created once. The second document's path-level `parameters`, `summary` and `description` are ignored.
- **Same method and path in two documents.** Both endpoints are added to their services, but `ApiData.endpoints` and the `ApiPath` method property keep only the later one.

## Version differences worth knowing

These are the places where the versions land differently in the model, and what the transform code does with each. The list is not exhaustive: the sections above describe what is read for every version.

- **Detection is by shape.** Schemas come from `components.schemas` and from `definitions` alike, and both end up as `ApiSchema` entries. A response header is read as a schema when it has a `type` key, and as a header object otherwise. A 2.0 header is therefore always treated as neither `required` nor `deprecated`.
- **Body.** 2.0 `in: body` parameters stay in `parameters` with target `body`, and `requestBody` is `undefined`. 3.x bodies are in `requestBody`. A generator that needs a body has to look in both places.
- **2.0 non-body parameters lose their type.** Keywords such as `type`, `format` and `items` sit on the parameter itself and are not read, so `schema` is `undefined`. A 2.0 `integer` query parameter has no schema in the model.
- **2.0 `formData` target.** The `in` value `formData` is passed through as written, so the target is `formData`. The type union lists `form`, which neither version uses. At runtime, treat `target` as a plain string.
- **3.x parameters and headers with `content`.** A parameter or header that defines its type in `content` instead of `schema` has `schema: undefined`.
- **2.0 response payloads.** The `schema` declared on a 2.0 response is not read, so `contentOptions` is empty and the payload does not appear in the endpoint at all.
- **Nullability.** 3.0 `nullable` and 3.1 `null` in type arrays set `nullable`. 2.0 has no such keyword. `x-nullable` is not read, so it appears only in `custom` as `nullable`.
- **Swagger `type: file`.** The transform has no case for it. It becomes `unknown` under the default `unknownTypeBehavior`.
- **3.1 tuples.** A schema with `prefixItems` gets `items: undefined`, because tuples are not modelled.
- **Numeric bounds.** Only `minimum` and `maximum` are read. `exclusiveMinimum` and `exclusiveMaximum` are dropped, in both their 3.0 boolean form and their 3.1 numeric form.
- **Not modelled.** `webhooks` (only `paths` are collected), `callbacks`, `servers`, security definitions, `consumes` and `produces`. Example values on parameters and media types are also not read.

## See also

- [Generation Pipeline](Generation%20Pipeline)
- [The AST](The%20AST)

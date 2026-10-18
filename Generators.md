A generator turns the parsed and normalized OpenAPI specification into files. gOAst ships generators for four
languages, and you can combine as many of them as you like in a single run — see
[Generation Pipeline](Generation%20Pipeline).

- [TypeScript](TypeScript%20Generators) — models, `fetch` clients, Angular services, network stubs and k6 clients.
- [Kotlin](Kotlin%20Generators) — models, OkHttp3 clients, Spring controllers and Spring reactive web clients.
- [Go](Go%20Generators) — models, `net/http` servers and `net/http` clients.
- [C#](CSharp%20Generators) — records, ASP.NET Core controllers, minimal APIs, FastEndpoints and `HttpClient` clients.

If none of them fits, you can write your own; every shipped generator is also extensible. See
[Generation Pipeline](Generation%20Pipeline) for the provider model and [The AST](The%20AST) for how generated
source code is built.

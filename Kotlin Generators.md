The following generators are available in the [`@goast/kotlin`](https://www.npmjs.com/package/@goast/kotlin) package:

- [Kotlin Models Generator](Kotlin%20Models%20Generator) — Kotlin data classes, interfaces and enums for the schemas of the specification.
- [Kotlin OkHttp3 Clients Generator](Kotlin%20OkHttp3%20Clients%20Generator) — API clients built on OkHttp3.
- [Kotlin Spring Controllers Generator](Kotlin%20Spring%20Controllers%20Generator) — Spring MVC controller interfaces for the endpoints of the specification.
- [Kotlin Spring Reactive Web Clients Generator](Kotlin%20Spring%20Reactive%20Web%20Clients%20Generator) — reactive API clients built on the Spring WebFlux `WebClient`.

All Kotlin generators share a common set of configuration options, described on each generator's page under
**Common Kotlin generator configuration**. Most of them depend on the output of the
[Kotlin Models Generator](Kotlin%20Models%20Generator), so add it to the pipeline first.

See [Generation Pipeline](Generation%20Pipeline) for how generators are combined and how they pass data to each other.

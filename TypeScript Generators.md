The following generators are available in the [`@goast/typescript`](https://www.npmjs.com/package/@goast/typescript) package:

- [TypeScript Models Generator](TypeScript%20Models%20Generator) — TypeScript types, interfaces and enums for the schemas of the specification.
- [TypeScript Fetch Clients Generator](TypeScript%20Fetch%20Clients%20Generator) — API clients built on the `fetch` API.
- [TypeScript Angular Services Generator](TypeScript%20Angular%20Services%20Generator) — injectable Angular services built on `HttpClient`.
- [TypeScript Easy Network Stubs Generator](TypeScript%20Easy%20Network%20Stubs%20Generator) — network stubs for tests, built on `easy-network-stub`.
- [TypeScript K6 Clients Generator](TypeScript%20K6%20Clients%20Generator) — clients for the [k6](https://k6.io) load-testing tool.

All TypeScript generators share a common set of configuration options, described on each generator's page under
**Common TypeScript generator configuration**. Most of them depend on the output of the
[TypeScript Models Generator](TypeScript%20Models%20Generator), so add it to the pipeline first.

See [Generation Pipeline](Generation%20Pipeline) for how generators are combined and how they pass data to each other.

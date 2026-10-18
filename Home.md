Welcome to the gOAst wiki!

**gOAst** (**g**enerative **O**pen**A**PI **s**pecification **t**ransformer) turns OpenAPI specifications into
source code. For an introduction to the project, see the
[README](https://github.com/MaSch0212/goast/blob/main/README.md).

## Concepts

Start here if you want to understand how gOAst works, extend a generator, or write your own.

- [Generation Pipeline](Generation%20Pipeline) — how a run is assembled from generators and how they share data.
- [The API Model](The%20API%20Model) — the normalized, version-independent model every generator consumes.
- [The AST](The%20AST) — the typed node tree used to emit source code, and how imports are handled.
- [Source Builders](Source%20Builders) — the text-emitting machinery underneath the AST.

## Generators

- [Generators](Generators) — everything that ships with gOAst.
    - [TypeScript](TypeScript%20Generators)
    - [Kotlin](Kotlin%20Generators)
    - [Go](Go%20Generators)
    - [C#](CSharp%20Generators)

Use the sidebar to navigate the wiki.

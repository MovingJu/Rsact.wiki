# Welcome to the Rsact wiki

**Rsact** is a React-flavored virtual DOM rendering engine for the terminal, written in Rust and exposed to C/C++ through a thin C ABI (`rsact-ffi`). Start with the [project README](https://github.com/MovingJu/Rsact#readme) for the pitch, the crate layout, and the quick-start; this wiki is for deeper, standalone walkthroughs that don't belong inline in a README.

## Pages

| Page | What it covers |
|---|---|
| [Component Tree](Component-Tree) | The v0.2.0 declarative layer: `Element` / `Key` / `Layout` / `Component` / `Tree` concepts, a nested-tree diagram, the reconciliation pipeline, a full `Tree::present` example, and this milestone's current limitations |

## Elsewhere

- [README](https://github.com/MovingJu/Rsact#readme) — the pitch, features, crate layout, quick start (Rust and C/C++), the v0.1 render pipeline, and the project roadmap
- [`rsact-core` README](https://github.com/MovingJu/Rsact/tree/main/crates/rsact-core#readme) — the same pipeline/component-tree material, scoped to the core crate, for docs.rs/crates.io visitors
- [CONTRIBUTING.md](https://github.com/MovingJu/Rsact/blob/main/CONTRIBUTING.md) — commit message and PR title conventions (enforced by CI)
- [Issue tracker](https://github.com/MovingJu/Rsact/issues) — the roadmap and open work, including the [v0.3.0 performance milestone](https://github.com/MovingJu/Rsact/issues/3)

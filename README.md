# Making systems do more with less.

I’m interested in building reliable, efficient software and removing unnecessary work from the systems we depend on. My focus is where infrastructure, performance engineering, developer tooling and applied AI meet.

## What I care about

- **Systems engineering:** distributed systems, networking, observability, Kubernetes and automation.
- **Performance and efficiency:** finding wasted CPU cycles, allocations and I/O, then proving the improvement on realistic workloads.
- **Software quality:** reproducible tests, property-based testing, formal models where useful, and secure software supply chains.
- **Agent systems:** durable workflows, memory and evaluation, and tools that help people solve operational problems reliably.

## Open-source work

A few examples of merged improvements:

- [ast-grep](https://github.com/ast-grep/ast-grep/pull/3247): reduce unnecessary work in structural search.
- [govex](https://github.com/govex-go/govex/pull/478): skip formatting generated code that the checker discards.
- [Archy](https://github.com/hslee16/Archy/pull/2097): reuse a dependency graph instead of rebuilding it.

[More contributions, issue reports, benchmark evidence and release tracking →](https://github.com/tot19/performance-energy-savings)

## Projects

| Project | Focus |
| --- | --- |
| [Performance &amp; energy savings](https://github.com/tot19/performance-energy-savings) | Help open-source software consume less electricity; distinguish measured performance from verified energy savings. |
| [Relay](https://github.com/tot19/relay) | An experimental self-hosted reference lab for durable, collaborative operations agents. |

**Measure first. Preserve correctness. Make the result reproducible.**

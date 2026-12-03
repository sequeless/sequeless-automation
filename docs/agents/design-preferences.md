# Design Preferences

## Philosophy

Design decisions in this project should prioritise:

1. **Minimal and modular.** Implement only what is needed. Avoid over-engineering or speculative design.
2. **Maintainable.** Favour clarity, loose coupling and high cohesion.
3. **Open to evolve.** Design to support future alternatives without major rewrites. Avoid locking into a single implementation.

## Architectural pattern: hexagonal (ports and adapters)

Each module holds one package under `org.sequeless.automation`:

- `automation-api` (`api`): public types and ports.
- `automation-core` (`core`): automation logic that implements the inbound ports.
- `automation-inprocess-adapter` (`inprocess`) and `automation-temporal-adapter` (`temporal`): adapters that implement the outbound ports.
- `automation-spring-boot-autoconfig` (`autoconfigure`): wires the core and the selected adapter.
- `automation-testkit` (`testkit`): contract test support.

Adapters depend on `automation-api`, never on `automation-core`. Only `automation-spring-boot-autoconfig` connects the core and the adapters.

`BoundaryRulesTest` (ArchUnit) enforces the package rules in every module, `automation-api` included.

## Adapter strategy

The host must set `sequeless.automation.adapter` to `inprocess` or `temporal`. Selection uses configuration, not code branching or feature flags. Contract tests in `automation-testkit` hold every adapter to the same guarantees.

## How agents should apply this

When grilling or recommending architecture:

1. **Ask about boundaries.** Does this logic belong in the core, or behind a new port in an adapter?
2. **Prefer ports to magic.** Propose a new port before baking a cross-cutting concern into core.
3. **Sketch adapters.** Suggest two or three plausible adapter implementations before settling a port.
4. **Avoid premature unification.** Do not merge similar concerns into one port until they share semantics.
5. **Configuration over code.** Recommend configurable adapter selection, not compile-time choices or constants.

## Reference

- **Decision records**: `docs/adr/`. Consult them before revisiting a design choice.
- **Glossary**: `GLOSSARY.md`, read before ADRs.

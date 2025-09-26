# Interoperability

In the QHPC context, *interoperability* means designing software layers so that **different organizations (vendors, labs, institutions) can independently implement those layers and have their implementations work together**. Achieving interoperability requires clear, stable interface contracts and rules about what behavior is required vs optional. It does **not** mean anything-goes — a vendor that “shortcuts” the stack by bypassing required interfaces (for example, a runtime that directly talks only to a vendor’s drivers and ignores the QHPC spec) would not be interoperable unless it still implements the core specification that other layers expect.

Key characteristics

* **Contract-driven** — interoperability is defined by a specification (the “QHPC spec”) that states the required API, semantics, data models, and behavior. Implementations must implement the mandatory parts of that contract to be considered interoperable.
* **Composable** — independently-built components can be composed into a functioning stack (runtime + tool pipeline + QHAL + interconnect manager + scheduler).
* **Discoverable capabilities** — implementations expose what they support (versions, optional features, limits) so other layers can adapt or negotiate behavior.
* **Graceful extension** — vendors may provide vendor-specific extensions, but these must not break the baseline contract; extensions should be discoverable and opt-in.
* **Versioned compatibility** — API versioning, deprecation policies, and compatibility guarantees minimize breakage across updates.
* **Testable & certifiable** — conformance tests and interoperability suites verify that an implementation matches the spec and works with other implementations.

Interoperability criteria (how to decide if an implementation is “interoperable”)

1. **Implements the mandatory API surface** described in the QHPC spec (not just parts of it).
2. **Adheres to semantic behavior** (not just function names) — e.g., error handling, timing guarantees, and data formats match the spec.
3. **Supports capability discovery and negotiation** (so other layers can adapt if optional features are missing).
4. **Does not rely on private, undocumented assumptions** in other layers.
5. **Provides stable versioned interfaces** and documents breaking changes, migrations, and deprecations.
6. **Passes conformance and interoperability tests** against a reference implementation or test harness.

Practical guidelines to design interoperable QHPC layers

* Define a **minimal mandatory API** and clearly mark optional/extension points.
* Require **capability queries** (e.g., `GET /capabilities`) so clients can detect what’s supported at runtime.
* Use **strict, versioned schemas** for wire formats and data models (JSON/Protobuf/FlatBuffers with schema versioning).
* Provide a **backwards-compatible extension mechanism** (namespaces, vendor-extension fields, or capability flags).
* Publish a **reference implementation** and a conformance test suite that vendors can run locally.
* Maintain a **compatibility matrix** / certification program that records which combinations of components are tested to work together.
* Encourage **adapters/shims**: an adapter can translate between a non-conforming vendor feature and the spec, providing a migration path without breaking consumers.
* Document **performance vs. interoperability trade-offs** so vendors can justify optimized or shortcut approaches and consumers can judge risk.

Examples

* **Interoperable (good)** — Vendor A implements the QHAL’s mandatory circuit submission API and capability discovery. They expose a vendor-extension for pulse scheduling, but the extension is namespaced and discoverable; runtimes that don’t need it ignore it.
* **Not interoperable (problematic)** — Vendor B ships a runtime that avoids the QHAL entirely and only speaks a private driver interface. Other runtimes and toolchains cannot call Vendor B’s runtime without using proprietary hooks; this is vendor lock-in and breaks interoperability.
* **Interoperable with adapters** — A vendor offers optimized direct paths for in-house tools but also ships an adapter that implements the QHPC spec façade so third-party runtimes and schedulers can interoperate.

Trade-offs & caveats

* **Performance vs openness**: Highly optimized, vendor-specific shortcuts can deliver performance but reduce portability and lock users in. Interoperability accepts some overhead to preserve portability and composability.
* **Scope of the spec matters**: The broader the mandated surface, the harder it is for vendors to implement; the narrower it is, the more variation will appear. Designing the right minimal baseline is critical.
* **Governance is required**: A living spec, versioning rules, conformance tests, and an authority (working group or standards body) reduce ambiguity and drift.

Quick checklist for an interoperable implementation

1. Implements all **mandatory** APIs from the QHPC spec.
2. Exposes **capabilities** and **version** at runtime.
3. Uses **stable, versioned data formats**.
4. Passes the **conformance test suite** and publishes results.
5. Provides **discoverable extensions** rather than breaking the baseline.


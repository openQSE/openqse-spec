# Milestones And Timeline

To ensure the openQSE community makes steady progress toward defining a
set of QHPC software layer specifications, it is important to establish
concrete milestones and a timeline to track progress.

The timeline below represents an initial draft. Two points are worth
highlighting:

   1. The timeline may appear aggressive; however, this will be mitigated by
      reusing as much existing work as possible, including prior designs and
      implementations such as QDMI, QRMI, and related efforts.
   2. The phases are not intended to follow a strict waterfall model.
      Execution is expected to be iterative. For example, the reference
      implementation is expected to inform specification discussions, which
      in turn may drive further refinements to the implementation.

```mermaid
timeline
    title Timeline (Draft)

    Phase 1 <br>(📅 February 2026)
        : 🔜 Review current architecture designs
        : 🔜 Identify use-cases
        : 🎯 Document use-cases

    Phase 2 <br>(📅 June 2026)
        : Based on architecture reviews 🡆 Identify software components
        : ⏳ Come to a consensus on unified architecture design
        : ⏳ Document most common terms
        : 🎯 openQSE Architecture v0.1 completed<br>Use-cases+<br>terms+<br>architecture<br> (ISC June, 2026)

    Phase 3 <br>(📅 November 2026)
        : Identify team for reference implementation
        : Reference Implementation
        : Iterative review of reference implementation
        : 🎯 Reference implementation v0.1 completed (SC November 2026)

    Phase 4 <br>(📅 June 2027)
        : Break into working groups for software layer specification
        : Specification Development
        : 🎯 openQSE Specification v0.1 completed (ISC 2027)
```

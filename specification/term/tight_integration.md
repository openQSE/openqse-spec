**Tight Integration**

An HPC/QC integration model where quantum and classical resources (CPUs, GPUs, QPUs) are allocated and coordinated simultaneously under a single job. This model emphasizes **low-latency communication** and deep coupling between HPC and quantum execution, but does **not necessarily require the ultra-fast, deterministic feedback loops** that are mandatory in **Realtime Integration**.

Key characteristics:

* **Simultaneous allocation**: HPC nodes and QPUs are reserved together for the duration of the job, ensuring both sets of resources are available when needed.
* **Concurrent workflows**: while the QPU executes a quantum circuit, the HPC portion of the job can continue with other tasks — for example, pre-processing inputs, analyzing partial results, or advancing parts of a simulation. This overlapping use of resources improves efficiency and reduces idle time.
* **Low-latency feedback loops**: supports data exchange between quantum and classical processors for hybrid algorithms like VQE or QAOA, but the feedback latency is generally not constrained by qubit coherence times.
* **Hardware-aware orchestration**: tight coordination between the hybrid runtime and scheduler ensures circuits are dispatched, results are collected, and classical post-processing proceeds without unnecessary delays.
* **Use cases**: hybrid applications where classical and quantum computation must be interleaved or overlapped efficiently, such as quantum-enhanced simulations, optimization workflows, or adaptive quantum experiments that **do not require realtime deterministic feedback**.

Tight integration allows HPC applications and QPUs to work in tandem, either in tightly coupled feedback loops or in **parallel, cooperative execution**, making it the most resource-efficient model for large-scale hybrid workloads. **For workloads that require feedback within qubit coherence times (e.g., QEC), the Realtime Integration model should be used instead.**

It is also possible for a single application to span both tight and realtime integration. For example, a QAOA algorithm may execute circuits under tight integration while simultaneously applying QEC decoding in realtime.


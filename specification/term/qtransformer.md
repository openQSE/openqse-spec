# Quantum Transformer

A tool that operates on a quantum circuit to apply a **specific transformation** while preserving compatibility with other components of the software stack. Transformers are designed to be modular and composable, allowing them to be used as part of a **pipeline of circuit processing steps**.

Key characteristics:

* **Targeted transformations**: examples include circuit cutting, gate reduction, qubit remapping, noise-aware optimizations, or domain-specific rewrites (e.g., chemistry or optimization workloads).
* **Domain specialization**: transformers may implement transformations that are tailored to particular application areas, hardware constraints, or algorithmic patterns.
* **Standardized interface**: all transformers expose the same API contract, making it possible to plug them into pipelines without custom integration effort.
* **Pipeline composition**: multiple transformers can be chained together, allowing complex preprocessing workflows to be built from simple, reusable components.
* **Integration with runtimes**: quantum runtimes can invoke transformers before circuit execution, enabling automatic preparation of circuits to meet the requirements of the target hardware or workload.

Quantum transformers provide the **building blocks of circuit preprocessing pipelines**, ensuring flexibility and reusability in adapting circuits for different hardware, algorithms, or performance goals.


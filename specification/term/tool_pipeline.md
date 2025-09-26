# Tool Pipeline

A software infrastructure that allows the quantum runtime to **organize and manage quantum transformers** into an ordered sequence of processing steps. The tool pipeline ensures that all quantum tasks associated with a given workflow are processed consistently before being executed on hardware.

Key characteristics:

* **Transformer orchestration**: provides mechanisms to query available quantum transformers, register new ones, and arrange them into a pipeline.
* **Workflow integration**: pipelines can be assigned to specific workflows, ensuring that every quantum circuit submitted under that workflow passes through the same transformation stages.
* **Consistency and reproducibility**: guarantees that preprocessing (e.g., circuit cutting, gate reduction, qubit remapping) is applied uniformly across multiple runs or jobs.
* **Extensibility**: supports adding, removing, or reordering transformers without modifying the core runtime or applications.
* **Runtime coupling**: integrates directly with the quantum runtime so that pipelines become part of the execution flow, preparing circuits automatically before dispatching them to quantum resources.

The tool pipeline provides the **organizational layer** for circuit transformations, enabling flexible, modular, and reproducible preprocessing of quantum workloads within hybrid HPC/QC applications.


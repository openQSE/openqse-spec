# Quantum Hardware Abstraction Layer (QHAL)

A software layer that exposes a **unified API** to the middleware and applications, allowing diverse quantum hardware to be accessed in a consistent way. Instead of requiring users or frameworks to interact directly with hardware-specific control stacks, the QHAL provides a standard interface while leaving room for vendors to supply their own low-level implementations.

Key characteristics:

* **Vendor extensibility**: hardware vendors implement the APIs defined by the QHAL, enabling their devices to integrate with higher-level frameworks without changing application code.
* **Multiple abstraction levels**:
  * **Circuit-level**: APIs to submit a circuit and retrieve results (e.g., run, cancel, query status).
  * **Pulse-level**: lower-level access to hardware operations, such as sending calibrated microwave or laser pulses for fine-grained control.
  * **Instruction Set Architecture (ISA)-level**: exposes a vendor’s quantum ISA, allowing optimization of gate sequences at the machine-instruction level.
* **Middleware integration**: middleware (e.g., hybrid runtimes, schedulers, workflow engines) interacts with the QHAL instead of directly with hardware backends, improving portability across devices.
* **Unification of heterogeneous hardware**: supports different QPU technologies (superconducting, trapped ions, neutral atoms, photonic, etc.) under a common API contract.

The QHAL is crucial for scaling HPC/QC integration because it **decouples applications and runtimes from hardware specifics**, enabling innovation at the hardware level without breaking user workflows.


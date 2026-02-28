# Quantum Computing Resource

A **quantum computing resource (QCR)** is a compute node within an HPC deployment that accepts a [quantum task](quantum_task.md), executes it, and returns the resultant output after execution.

---  

### Key characteristics:

* A QCR provides the resource management and reservation semantics necessary for deployment within HPC environments.
* QCRs often include classical computing sufficient to support their own execution needs (e.g. hardware control systems, task queueing, etc.) but are not expected to support _additional_ classical processing steps directly.
* QCRs _may be_ physical hardware devices, but also be an _emulation_ of [QPU hardware](qpu-hardware.md) or a mathematical [simulation](simulator.md).
* **Tightly integrated classical compute**: unlike standard HPC nodes, this classical compute exists primarily to support the quantum workload — for example, real-time quantum error correction, fast feedback loops in variational algorithms (VQE/QAOA), or pulse-level control and calibration.
* **Hardware cohesion**: the integration ensures low-latency communication between QPU and classical controllers, critical for tasks where frequent interaction is required.
* **Resource sizing**: the exact computational power of the classical component depends on the application and hardware requirements, but it must be sufficient to handle feedback, optimization, or preprocessing that cannot be efficiently offloaded to a remote HPC.
* **Use cases**: executing quantum tasks with tight feedback loops, real-time quantum error correction, adaptive hybrid algorithms, and other workflows where the required classical processing must occur on-site with the QPU, because returning data to an external HPC node would introduce unacceptable latency or disrupt synchronous execution.



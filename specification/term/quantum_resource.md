# Quantum Computing Resource

A **quantum resource** is a processing node that accepts a [coherent program](coherent_program.md), executes it, and returns the resultant qubit output after execution. It _may be_ physical hardware, but could alternately be an _emulation_ of [QPU hardware](qpu-hardware.md) or a mathematical [simulation](simulator.md).

Quantum resources may include necessary classical processing capabilities to support their own execution needs, but are not expected to support additional classical pre- or post-processing steps directly.

---  

Key characteristics:

* **Tightly integrated classical compute**: unlike standard HPC nodes, this classical compute exists primarily to support the quantum workload — for example, real-time quantum error correction, fast feedback loops in variational algorithms (VQE/QAOA), or pulse-level control and calibration.
* **Dedicated service**: these classical resources are constrained to operate **only in service of quantum execution**, rather than general-purpose HPC tasks.
* **Hardware cohesion**: the integration ensures low-latency communication between QPU and classical controllers, critical for tasks where frequent interaction is required.
* **Resource sizing**: the exact computational power of the classical component depends on the application and hardware requirements, but it must be sufficient to handle feedback, optimization, or preprocessing that cannot be efficiently offloaded to a remote HPC.
* **Use cases**: executing quantum circuits with tight feedback loops, real-time quantum error correction, adaptive hybrid algorithms, and other workflows where the required classical processing must occur on-site with the QPU, because returning data to an external HPC node would introduce unacceptable latency or disrupt synchronous execution.



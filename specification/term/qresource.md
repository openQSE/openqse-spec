# Quantum Resource

A quantum resource is more than just a quantum processing unit (QPU); it is the **full set of tightly integrated components required to execute quantum operations efficiently**. This includes the QPU itself, associated control hardware (e.g., arbitrary waveform generators, pulse modulators), and classical compute elements that operate in close coordination with the quantum device.

Key characteristics:

* **Tightly integrated classical compute**: unlike standard HPC nodes, this classical compute exists primarily to support the quantum workload — for example, real-time quantum error correction, fast feedback loops in variational algorithms (VQE/QAOA), or pulse-level control and calibration.
* **Dedicated service**: these classical resources are constrained to operate **only in service of quantum execution**, rather than general-purpose HPC tasks.
* **Hardware cohesion**: the integration ensures low-latency communication between QPU and classical controllers, critical for tasks where frequent interaction is required.
* **Resource sizing**: the exact computational power of the classical component depends on the application and hardware requirements, but it must be sufficient to handle feedback, optimization, or preprocessing that cannot be efficiently offloaded to a remote HPC.
* **Use cases**: executing quantum circuits with tight feedback loops, real-time quantum error correction, adaptive hybrid algorithms, and other workflows where the required classical processing must occur on-site with the QPU, because returning data to an external HPC node would introduce unacceptable latency or disrupt synchronous execution.

A quantum resource is therefore a **holistic unit** combining quantum and supporting classical capabilities, designed to execute quantum workloads with minimal latency and maximal fidelity.


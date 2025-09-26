# Quantum Compiler

A compiler that translates the output of a quantum transpiler (or high-level quantum program) into **low-level control instructions** that can be executed on quantum hardware.

Key characteristics:

* **Pulse generation**: converts ISA-level gate instructions into hardware-specific pulse sequences (e.g., calibrated microwave or laser signals).
* **Hardware integration**: interfaces with the control electronics of the QPU (arbitrary waveform generators, laser drivers, microwave sources).
* **Error-aware execution**: adapts compiled pulses to hardware calibration data, qubit frequencies, and timing constraints.
* **Device specificity**: the output is tightly coupled to the characteristics of a particular QPU model and vendor.
* **Execution readiness**: produces a representation that can be directly scheduled and executed on hardware.

The quantum compiler is responsible for **bridging the final gap from abstract instructions to physical operations**, ensuring that a logical quantum circuit can be executed reliably on a device.


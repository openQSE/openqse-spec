# Transpiler

A software component that converts a quantum program or circuit expressed in a **generic gate set** into the **native gate set** of a specific quantum hardware backend. Unlike quantum transformers, which can perform domain-specific or algorithmic transformations, the transpiler’s role is narrowly focused on **hardware adaptation**.

Key characteristics:

* **Gate set translation**: rewrites high-level or abstract quantum gates into the exact set of native gates supported by the target device.
* **Topology mapping**: ensures the circuit respects the qubit connectivity of the hardware by inserting routing operations such as swaps.
* **Device targeting**: produces a circuit ready for execution on a specific backend, but still at the *gate level* (not pulses).
* **Separation of concerns**: does not subsume general circuit transformations (e.g., circuit cutting, depth reduction, or qubit remapping), which are handled by independent **quantum transformers**.
* **Pipeline integration**: can operate as one stage in the tool pipeline, typically after high-level transformations but before compilation to pulse-level instructions.

The transpiler is distinct from the **quantum compiler**: while the transpiler lowers the circuit to a hardware-specific *gate-level representation*, the compiler translates that gate sequence further into **pulse-level instructions** consumable by the device’s control electronics.


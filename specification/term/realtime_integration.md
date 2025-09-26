**Realtime Integration**

An HPC/QC integration model where classical and quantum resources interact **within the coherence time of the qubit**. This model is essential for operations that require **immediate classical feedback** during quantum execution, such as quantum error correction (QEC) and fast adaptive control.

Key characteristics:

* **Ultra-low-latency feedback**: classical processing (e.g., syndrome decoding, pulse adjustments) occurs fast enough to influence ongoing quantum operations without exceeding qubit coherence limits.
* **Tightly coupled resources**: the QPU and classical processors are co-located or connected via a low-latency interconnect, often within the same quantum resource.
* **Deterministic timing**: execution guarantees and predictable latency are critical to ensure correct operation of error correction cycles or fast adaptive experiments.
* **Specialized classical computation**: classical processing may include AI-assisted error decoding, control pulse generation, or real-time measurement analysis, and is typically **dedicated to supporting quantum execution**.
* **Use cases**: quantum error correction, real-time adaptive experiments, pulse-level feedback control, and other tasks where delays longer than microseconds to milliseconds could compromise quantum computation.

Realtime integration is distinct from **tight integration** in that it is constrained by qubit coherence and demands deterministic, immediate interaction. While tight integration can support VQE, QAOA, or other hybrid algorithms with overlapping classical/quantum workflows, **realtime integration is required only for applications where feedback must occur faster than the qubit decoherence time**.


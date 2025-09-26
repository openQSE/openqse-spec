# Loose Integration

An HPC/QC integration model where classical and quantum components of a workload are not tightly coupled. Instead, the computation can be divided into classical portions and quantum portions that are executed in an interleaved or sequential manner, without requiring low-latency communication between HPC nodes and the QPU.

Key characteristics:

* **Workflow-driven orchestration**: often managed by workflow engines (e.g., CWL, Airflow, FireWorks, Parsl) that can queue and chain tasks, sending quantum portions to a QPU or quantum cloud service when needed.
* **Relaxed coupling**: quantum execution is decoupled from classical control loops, reducing the need for specialized interconnects or co-located HPC/QPU hardware.
* **Asynchronous execution**: quantum tasks may be submitted, executed, and returned independently of the classical portion, allowing greater flexibility in scheduling.
* **Use cases**: suitable for problems where quantum subroutines are relatively infrequent, long-running, or tolerant of higher communication latency (e.g., parameter sweeps, batched quantum circuit execution).

Loose integration emphasizes flexibility and portability, enabling quantum resources to be used as accelerators in a workflow without requiring them to be embedded directly into the HPC execution path.


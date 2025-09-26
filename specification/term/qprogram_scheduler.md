# Quantum Program Scheduler

A lower-level scheduler responsible for managing the execution of **quantum programs on quantum resources**, distinct from system-level schedulers such as SLURM. While SLURM (or similar HPC schedulers) allocate hybrid jobs that may include access to quantum hardware, the quantum program scheduler coordinates the actual **dispatch and execution** of quantum workloads on the quantum device.

Key characteristics:

* **Intra-resource scheduling**: schedules quantum programs from multiple hybrid jobs onto the shared quantum resource.
* **Fairness and priority**: supports policies that balance fairness across users, enforce priority queues, or optimize throughput.
* **Walltime enforcement**: ensures quantum program execution respects the walltime allocated to the parent hybrid job by the HPC scheduler.
* **Algorithmic flexibility**: can implement different scheduling policies (e.g., round-robin, backfilling, priority-based, or QoS-aware scheduling).
* **Integration with runtime**: interacts closely with the **quantum runtime** to dispatch circuits, monitor status, and return results efficiently.
* **Resource-aware**: accounts for device-specific constraints (e.g., calibration cycles, queue depth, qubit availability) when scheduling workloads.

The quantum program scheduler bridges the gap between **HPC job scheduling** and **low-level quantum hardware execution**, ensuring efficient, fair, and policy-driven access to shared quantum resources within hybrid HPC/QC environments.


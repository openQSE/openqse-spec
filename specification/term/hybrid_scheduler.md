# Hybrid Scheduler

A workload scheduler that manages both classical HPC resources (CPUs, GPUs, memory, interconnects) and quantum resources (QPUs, quantum simulators, quantum emulators). Like traditional schedulers such as SLURM, PBS, or LSF, it handles job submission, queueing, and resource allocation — but it is extended to understand and manage the unique characteristics of quantum hardware.

Key characteristics:

* **Unified resource management**: allocates both HPC and quantum resources under a single job submission, allowing hybrid jobs to request nodes, GPUs, and QPUs together.
* **Quantum awareness**: tracks the state of quantum resources (availability, calibration status, queue depth, fidelity metrics) to make informed scheduling decisions.
* **Policy enforcement**: enforces allocation policies that span heterogeneous resources, such as prioritizing QPU access or balancing workload between simulators and real hardware.
* **Integration with runtimes**: works with hybrid runtimes to coordinate execution, ensuring quantum kernels are dispatched at the right time within a larger HPC workflow.
* **Support for heterogeneous jobs**: leverages concepts from multi-resource scheduling in HPC (e.g., CPU+GPU jobs) and extends them to include QPUs.

A hybrid scheduler is central to HPC/QC integration, as it allows quantum resources to be treated as first-class citizens within existing HPC scheduling frameworks.


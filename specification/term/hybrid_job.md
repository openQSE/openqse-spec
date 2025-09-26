# Hybrid Job

A workload that runs across both classical HPC resources and quantum processing units (QPUs). In this model, the main program executes on traditional compute nodes (CPU and/or GPU) while selected portions of the computation — typically expressed as quantum circuits or quantum kernels — are offloaded to a QPU.

Key characteristics:

* **Classical control, quantum acceleration**: the HPC nodes handle the overall orchestration, pre- and post-processing, and iterative algorithms (e.g., VQE or QAOA loops), while the QPU executes the quantum subroutines.
* **Tightly coupled execution**: quantum tasks are interleaved with classical computation steps, often requiring low-latency communication between the HPC environment and the QPU.
* **Resource integration**: submitted through the HPC scheduler (e.g., SLURM, PBS, LSF) as a single job that allocates both HPC and QC resources.
* **Use cases**: hybrid jobs are essential for algorithms where quantum hardware cannot yet handle full-scale problems independently, but can provide acceleration for subproblems (e.g., optimization, quantum chemistry, machine learning).

A hybrid job is therefore the fundamental execution unit in HPC/QC integration, enabling workflows to leverage the strengths of both HPC and quantum computing in a coordinated manner.


# Quantum Runtime

A software layer that provides an **abstraction for executing quantum workloads**, similar to how a GPU runtime allows applications to launch kernels, query status, and retrieve results. The quantum runtime sits above the hardware abstraction layer (QHAL) and interacts with one or more quantum resources to execute quantum programs efficiently.

Key characteristics:

* **Kernel execution interface**: allows applications to submit quantum circuits or subroutines, monitor execution, and collect results without managing low-level hardware details.
* **Pipeline support**: can set up **pre-processing pipelines**, such as circuit cutting, gate reduction, or qubit remapping, to optimize circuits before execution. On the **post-processing side**, it can aggregate results, perform classical processing, or combine outputs from multiple executions.
* **Multi-resource management**: orchestrates execution across multiple quantum resources, distributing work according to user-defined or system-defined policies.
* **Policy-driven scheduling**: supports allocation strategies such as load balancing, prioritization of jobs, or selection of resources based on availability, fidelity, or latency.
* **Portability**: abstracts away hardware differences, enabling the same application to run on different quantum backends with minimal changes.

The quantum runtime is therefore the **execution backbone for hybrid quantum applications**, providing a unified interface for program submission, pre- and post-processing pipelines, resource coordination, and workflow orchestration across heterogeneous quantum devices.


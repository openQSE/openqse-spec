# Hybrid Compiler

A compiler that can process and translate programs containing both classical (HPC) and quantum instructions. Unlike traditional compilers that target only CPUs or GPUs, a hybrid compiler understands quantum programming models (such as QASM, OpenQASM, or Quil) alongside classical programming languages (such as C, C++, or Python).

The role of the hybrid compiler is to:

* **Parse hybrid code**: accept codebases where quantum kernels (quantum subroutines) are embedded in classical HPC workflows.
* **Generate machine instructions**: produce target-specific output for both the HPC environment (e.g., optimized MPI/OpenMP code) and the quantum backend (e.g., QPU-specific gates or quantum assembly).
* **Optimize jointly**: apply optimizations across classical and quantum boundaries, such as minimizing communication overhead, reducing quantum circuit depth, or scheduling quantum tasks efficiently on available QPUs.
* **Support heterogeneous targets**: manage compilation for simulations on classical HPC resources as well as execution on real quantum devices.

In short, a hybrid compiler bridges the gap between HPC and QC, enabling a single program to orchestrate high-performance classical computation while invoking quantum operations as subroutines.


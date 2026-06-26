# openQSE Software Architecture High level Design

## Table Of Contents

| Title |
| --- |
| [Overview](#overview) |
| [Requirements](openqse-req.md) |
| [Design](#design) |
| [Admission Control](#admission-control) |
| [Device Scheduler](#device-scheduler) |

## Overview

This document is a detailed design companion to the openQSE reference
architecture introduced in [Quantum-HPC Software Stacks and the openQSE
Reference Architecture: A Survey](https://arxiv.org/pdf/2604.20912). That paper
surveys nine production QHPC stacks. Its main contribution is a vendor-neutral
reference architecture that captures common layer boundaries across those
systems.

This HLD expands those layer boundaries into a concrete runtime design. It
defines the responsibilities of each layer. It also identifies the information
that crosses each boundary and the policies that should remain pluggable. The
goal is to expose interfaces that can become interoperable across
implementations, and eventually serve as candidates for standardization.

## Design

### System-Level Resource Entitlement

The first decision happens before the application starts. A user submits a job
that requests access to quantum resources. That request must include enough
information for QPU admission control to decide whether the target resource can
handle the expected quantum load during the lifetime of the application. At a
minimum, the request should describe the expected number of circuits, qubit
requirements, circuit depth, shot counts, and the expected mix of one-qubit and
two-qubit gates.

The system resource manager evaluates the request against admission rules,
credit policy, allocation state, and site policy. Device-specific admission
control may be part of this evaluation, since the credit cost of a job is tied
to the characteristics and limits of the QPU being requested. If the request is
accepted, the job receives a resource allocation, reservation, or lease, and
only then does the application begin execution.

The system should support both pure quantum jobs and hybrid jobs that require
classical HPC resources and quantum resources at the same time. A pure quantum
job may need only QPU admission control and a quantum resource allocation. A
hybrid job must be evaluated against both classical resource availability and
quantum resource admission. The application should not start until all required
resource classes are granted together, otherwise the job can deadlock or waste
one resource while waiting for the other.

```text
User submits job
    -> system-level resource request
    -> admission / credit / policy check
    -> resource allocation or lease
    -> application starts
```

During application execution, the runtime may still validate that a task fits
within the granted resource. That validation is not the same as system-level
admission. It protects the allocation boundary and prevents invalid task
submissions.

### Application Intent

Applications should be able to express quantum work at more than one level.
Some applications submit a single quantum task. Others build a linear stream
of operations, and more advanced cases need a runtime representation with
classical and quantum dependencies.

The runtime needs to support graphs that are constructed and extended while
the application runs. A quantum application may not know the full workload
before execution starts. Classical computation, measurement results,
calibration data, queue state, or convergence logic can determine which
quantum tasks are created next. This makes a purely static, precompiled
workflow too restrictive for adaptive applications.

The runtime should preserve this intent long enough to make useful placement
and scheduling decisions. It should not reduce every request to an opaque
device submission too early.

#### Relevant Analogs

Several existing runtime systems use related patterns. They separate the
application's expression of work from the policy that schedules the work, which
supports the need for a runtime layer rather than only a static compile step.

- [StarPU](https://starpu.gitlabpages.inria.fr/) is a heterogeneous CPU/GPU
  runtime where the application provides task implementations, constraints, and
  a task graph. The runtime handles dependencies, heterogeneous scheduling, and
  data movement.
- [Dask task graphs](https://docs.dask.org/en/stable/graphs.html) model tasks
  as graph nodes and dependencies as edges, then let schedulers execute the
  graph while respecting those dependencies.
- [Dask scheduling](https://docs.dask.org/en/stable/scheduling.html) separates
  graph construction from scheduler choice, including local and distributed
  schedulers.
- [PyTorch autograd](https://docs.pytorch.org/docs/2.12/notes/autograd.html)
  rebuilds its graph dynamically each iteration, which allows normal Python
  control flow to change graph shape at runtime.
- [Legion](https://legion.stanford.edu/overview/) is especially relevant for
  HPC. It supports dynamic decisions about task placement, data partitioning,
  and runtime mapping while separating correctness from performance policy.
- [Ray](https://arxiv.org/abs/1712.05889) was designed for AI applications
  with a dynamic execution engine that supports both task-parallel and
  actor-based computations.

### Runtime Layer

The runtime layer begins after system-level entitlement has been granted. It
does not decide whether the user job should run. Instead, it represents the
application's quantum work, resolves dependencies, applies tool pipelines,
binds work to runtime resources, and drives work toward scheduling and
submission.

The core runtime constructs are runtime graphs, tasks, Devices, Device Meshes,
tool pipelines, event queues, and completion queues. These constructs give the
application a consistent interface for single-device and multi-device
execution while keeping provider-specific submission behind lower layers.

#### Runtime Workflow

```mermaid
flowchart TD
    App[Application]
    RGraph[Runtime Graph]
    Pipeline[Tool Pipeline]
    TargetMap[Target Map]
    NodeReq[Node Target Requirement]
    Device[Device]
    Mesh[Device Mesh]
    MeshSched[Mesh Scheduler]
    DeviceSched[Device Scheduler]
    Submit[Submission Adapter]
    Provider[Provider API]

    App -->|builds| RGraph
    App -->|binds| TargetMap
    RGraph -->|ready tasks| Pipeline
    Pipeline --> NodeReq
    NodeReq --> TargetMap
    TargetMap -->|specific device| Device
    TargetMap -->|typed mesh| Mesh
    Mesh --> MeshSched
    MeshSched --> Device
    Device --> DeviceSched
    DeviceSched --> Submit
    Submit --> Provider
```

#### Runtime Sequence

```mermaid
sequenceDiagram
    participant App as Application
    participant RGraph as Runtime Graph
    participant Pipeline as Tool Pipeline
    participant TargetMap as Target Map
    participant Scheduler as Scheduler
    participant Submit as Submission Adapter
    participant Backend as Provider Backend

    App->>RGraph: Build runtime graph
    App->>RGraph: Bind runtime graph to target map
    App->>RGraph: run()
    RGraph->>RGraph: Resolve dependencies
    RGraph->>Pipeline: Release ready task
    Pipeline->>TargetMap: Resolve node target requirement
    alt Resolves to Device
        TargetMap->>Scheduler: Queue task on Device
    else Resolves to typed Device Mesh
        TargetMap->>Scheduler: Select Device through mesh policy
    end
    Scheduler->>Submit: Dispatch scheduled task
    Submit->>Backend: Create provider job
    Backend-->>Submit: Status and result
    Submit-->>Scheduler: Lifecycle update
    Scheduler-->>RGraph: task completed or failed
    RGraph-->>App: Completion event and result metadata
```

#### Qtask

A qtask is one unit of quantum work. It is a runtime envelope around an opaque
quantum payload. The payload may be a Qiskit `QuantumCircuit`, OpenQASM, Quil,
QIR, MLIR, a provider-native object, or another intermediate representation.
The runtime should not require one canonical circuit representation in order to
schedule or track the qtask.

The qtask envelope carries the information the runtime needs without looking
inside the payload. This includes a task identifier, payload format, inline
payload or payload reference, execution options, resource requirements,
placement hints, priority, lifecycle state, result routing, metadata, and
provenance. Scheduling policy should operate on this envelope and on explicit
task metadata, not by parsing the payload. If a policy needs qubit count,
circuit depth, two-qubit gate count, estimated runtime, or fidelity estimates,
those values should be supplied as qtask metadata by the frontend, admission
layer, or tool pipeline.

Payload interpretation belongs to the tool pipeline and submission adapter. The
tool pipeline must be configured to understand the qtask payload format so it
can validate, transform, lower, or annotate the payload. The submission adapter
then receives a provider-compatible payload and performs the provider-specific
job operation.

```text
qtask = runtime envelope + opaque payload + payload format metadata
```

A qtask should not be bound directly to a device by the application. It is
released by a runtime graph when its dependencies are satisfied.

##### Relevant Analogs

GPU runtimes use a similar split between an opaque executable payload and
explicit launch metadata. In NVIDIA CUDA, `cudaLaunchKernel` takes a kernel
function plus launch configuration such as grid dimensions, block dimensions,
dynamic shared memory, kernel arguments, and stream. CUDA graph kernel nodes
carry the same kind of metadata through `cudaKernelNodeParams`, which includes
the kernel function, launch geometry, arguments, and shared-memory settings.

AMD ROCm/HIP follows the same pattern. `hipLaunchKernelGGL` launches a kernel
with explicit grid dimensions, block dimensions, dynamic shared memory, stream,
and kernel arguments. HIP graph APIs also represent dependencies and kernel
node parameters separately from the kernel implementation.

These GPU interfaces do not require the scheduler or graph runtime to inspect
the kernel body in order to launch or order work. They use explicit metadata
around an opaque compute payload. The qtask model applies the same pattern to
quantum work: the payload remains opaque, while the runtime envelope carries
the scheduling, resource, placement, and lifecycle metadata needed by the
runtime.

- NVIDIA CUDA Runtime API, `cudaLaunchKernel`:
  <https://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__EXECUTION.html>
- NVIDIA CUDA Runtime API, `cudaKernelNodeParams`:
  <https://docs.nvidia.com/cuda/cuda-runtime-api/structcudaKernelNodeParams.html>
- NVIDIA CUDA graph management APIs:
  <https://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__GRAPH.html>
- AMD ROCm/HIP C++ language extensions, `hipLaunchKernelGGL`:
  <https://rocm.docs.amd.com/projects/HIP/en/latest/how-to/hip_cpp_language_extensions.html>
- AMD ROCm/HIP graph management APIs:
  <https://rocm.docs.amd.com/projects/HIP/en/latest/reference/hip_runtime_api/modules/graph_management.html>

#### Runtime Graph

A runtime graph is the runtime representation of application work that has
entered the runtime layer. It is not a workflow engine or a programming
language. It is a lower-level construct that captures when already-defined work
units become schedulable and where they are allowed to run.

The graph can contain quantum task nodes, classical task nodes, and
control/dependency nodes. A quantum node releases a qtask when its dependencies
are satisfied. A classical node can represent CPU or GPU work owned by the
runtime, such as preprocessing, postprocessing, feedback logic, or a classical
kernel that produces inputs for later quantum work. If the classical work stays
inside the application process and does not need runtime scheduling, it does
not need to become a graph node.

The runtime graph represents scheduling dependencies, not programming
semantics. It may encode the following dependency types:

- Ordering dependency. Node B cannot be released until node A reaches a
  terminal state. This is simple run-after sequencing.
- Parallel eligibility. Nodes with no dependency edge between them may be
  released concurrently, subject to resource policy. The graph does not need a
  special parallel-language construct, because parallelism follows from the
  absence of ordering or data dependencies.
- Data dependency. Node B consumes a declared output artifact from node A. The
  runtime tracks artifact readiness and passes artifact references, not
  arbitrary variables or language-level values.
- Conditional release. Node B is released only if a prior node produces a
  runtime-visible status or metadata value that matches a simple predicate.
  This should be restricted to coarse lifecycle or result metadata, not general
  program control flow.
- Resource or placement constraint. Node B requires a device type, capability,
  locality, affinity, or anti-affinity relation. This is scheduling metadata,
  not program semantics.

This boundary should remain explicit. The runtime graph may represent
readiness, ordering, artifact availability, coarse conditional release,
placement constraints, and lifecycle tracking. It should not encode loops,
functions, arbitrary expressions, variable scope, type systems, rich branching
logic, or language-level quantum/classical semantics.

A single qtask is represented as a runtime graph with one quantum node. A
stream is represented as a restricted linear runtime graph. This keeps
execution on one path instead of creating separate semantics for tasks,
streams, and graphs.

```text
Application builds graph
    -> graph binds to target map
    -> graph.run()
    -> graph executor releases ready task
    -> task declares target requirement
    -> target map resolves requirement to Device or typed Device Mesh
    -> Device queues task, or typed Device Mesh selects a Device
    -> selected Device schedules/submits task
```

##### Relevant Analogs

Quantinuum Guppy is a useful contrast. Guppy is a Python-embedded quantum
programming language for high-level hybrid quantum programs with complex
control flow. It expresses the program. The runtime graph proposed here does
not try to provide that language layer. It only expresses when already-defined
work units become schedulable and where those units are allowed to run.

This distinction keeps the runtime graph smaller than a Guppy-like language.
High-level program construction, loops, typed quantum/classical semantics, and
rich control flow should remain in the application, a quantum programming
language, or an external workflow system. The runtime graph receives the work
units that those layers produce and manages dependency readiness, placement,
scheduling, lifecycle tracking, and completion reporting.

- GUPPY: Pythonic Quantum-Classical Programming:
  <https://arxiv.org/abs/2510.12582>
- Imperative Quantum Programming with Ownership and Borrowing in Guppy:
  <https://arxiv.org/abs/2510.13082>

#### Target Map

A target map is the binding context for a runtime graph. It maps a node's
target requirement to the runtime resource abstraction that can satisfy it. It
is not a scheduler. It is closer to a routing table that tells the graph
executor whether a ready task should go to a specific Device or to a typed
Device Mesh.

Each graph node declares a target requirement. The requirement can be explicit,
such as a specific Device identifier, or abstract, such as a required Device
type and capability set. The target map resolves that requirement against the
resources granted to the application.

```text
target_map:
    cpu -> CPU Device Mesh
    gpu -> GPU Device Mesh
    qpu -> QPU Device Mesh
    ornl-iqm-20q -> specific QPU Device
```

```text
node_a target requirement: type=cpu
node_b target requirement: type=gpu, min_memory_gb=40
node_c target requirement: type=qpu, min_qubits=20
node_d target requirement: device_id=ornl-iqm-20q
```

In this example, `node_a` resolves to the CPU mesh, `node_b` resolves to the
GPU mesh, `node_c` resolves to the QPU mesh, and `node_d` resolves directly to
the named Device. If resolution returns a Device, the task is queued for that
Device. If resolution returns a Device Mesh, the mesh policy selects the
concrete Device.

The target map lets one runtime graph contain CPU, GPU, and QPU nodes without
binding the whole graph to one execution target. It also keeps type-specific
placement policy inside typed meshes while the graph executor remains
responsible for dependency resolution and cross-type sequencing.

#### Device

A Device is the runtime abstraction for one schedulable execution target. The
same base abstraction can represent a CPU, GPU, QPU, simulator, or service.
The device type is an attribute of the Device rather than a separate top-level
abstraction. This lets the runtime keep one lifecycle and scheduling interface
while still allowing type-specific behavior through capability blocks and
adapters.

All Devices should expose a common view that includes identity, type,
availability, load, queue state, telemetry, lifecycle events, execution limits,
and a submission path. Type-specific data should live in typed capability
blocks. A QPU capability block can expose qubit count, coupling graph, gate set,
calibration data, shot support, and placement constraints. A GPU capability
block can expose accelerator memory, vendor, compute capability, kernel support,
and locality. A CPU capability block can expose core count, memory limits,
process launch constraints, and locality.

Applications define task nodes that target Devices through requirements rather
than by calling provider-specific APIs. A node may require a specific Device,
such as `ornl-iqm-20q`, or a class of Devices, such as `type=qpu` with at least
20 qubits. The runtime graph binds a target map that maps those requirements
to concrete Devices or typed Device Meshes.

When a node resolves to a Device, the ready task is queued for that Device and
scheduled by the Device-level policy.

#### Device Mesh

A Device Mesh is the runtime abstraction for a set of Devices of the same
type. A QPU mesh contains QPUs. A GPU mesh contains GPUs. A CPU mesh contains
CPU execution targets. This keeps each mesh as a policy domain for one class
of work instead of forcing one scheduler to reason about incompatible payloads,
capabilities, and submission mechanisms.

The runtime graph can still contain heterogeneous work. It does so by binding
a target map that contains one or more typed meshes. A CPU node resolves to a
CPU Device or CPU mesh. A GPU node resolves to a GPU Device or GPU mesh. A QPU
node resolves to a QPU Device or QPU mesh. Cross-type sequencing remains in
the runtime graph, while same-type placement remains inside the typed mesh.

A typed mesh can expose an aggregate view of the Devices it owns, including
their capabilities, load, queue state, availability, calibration quality,
topology, locality, and policy constraints.

The mesh acts as a policy boundary. An application can configure selection
policies on the mesh, and every compatible task released into that mesh is
evaluated through those policies before it reaches a concrete Device. A policy
can prefer devices by load, queue depth, calibration quality, connectivity,
estimated runtime, fairness rules, or application-provided placement hints. If
the application does not configure a policy, the mesh can use a default such as
round-robin, least-loaded, or shortest-queue placement.

This is similar in spirit to Lustre Networking LNet User Defined Selection
Policy, where a user or site policy influences target selection without
forcing the application to hard-code every endpoint decision. Execution through
the mesh does not imply that every task runs on every Device. Broadcast,
aggregate query, or distributed execution behavior should be explicit mesh
operations or policies.

#### Tool Pipeline

A tool pipeline manages transformations applied to qtasks before scheduling or
submission. It can contain compiler passes, circuit cutting, gate reduction,
mapping, validation, or provider-specific lowering steps. A single pipeline can
be bound to one or more runtime graphs so that the same processing policy is
applied to all qtasks released by those graphs.

The pipeline may use classical HPC resources when transformations are
expensive. This keeps compiler and preprocessing policy visible to the runtime
instead of hiding it inside provider submission code.

Dynamically allocating classical resources for each small compiler pass can be
inefficient. The setup cost may be larger than the compilation work itself,
especially when a pass runs for only a short time. One way to handle this is to
run compilation and preprocessing as runtime services on a small pool of HPC
nodes. The tool pipeline can offload work to those services instead of creating
a new allocation for every transformation.

This introduces a sizing tradeoff. If the compiler-service pool is too small,
quantum work may wait behind compilation. If it is too large, the pool may sit
idle when few quantum workloads are active. The runtime should therefore treat
these services as managed resources with queue state, load, and policy
controls, rather than assuming that unlimited classical preprocessing capacity
is always available.

#### Event And Completion Queues

An event queue receives runtime or Device events. A Device can have zero or
more event queues. If no event queue is bound, events may still be generated by
the provider or service, but the application does not receive them through this
runtime interface. Multiple event queues can be used to separate event classes
such as health changes, calibration updates, queue-state changes, and job
lifecycle transitions.

A runtime graph should have a completion sink rather than requiring one fixed
completion mechanism. The completion sink is the graph-facing interface that
receives normalized completion events from the scheduler, Device, or submission
layer. The graph executor uses those events to update node state, record
results, and release downstream nodes.

```text
graph executor releases task
    -> scheduler/device submits task
    -> provider completes task
    -> submission/device layer emits completion event
    -> completion sink receives event
    -> graph executor updates node state and releases downstream nodes
```

The completion sink can be implemented in several ways:

- Polling. A completion queue stores completed task events. The graph executor
  or application polls and drains the queue.
- Notification. The graph executor registers a callback or event endpoint. The
  Device or submission layer pushes completion events when task state changes.
- Hybrid. A callback or event endpoint receives provider notifications and
  pushes normalized events into a queue that the graph executor consumes. This
  decouples provider callbacks from graph execution logic.

Completion ordering depends on graph policy and execution mode. A strict
sequential graph can preserve completion order. A graph that releases
independent tasks in parallel may receive completions out of submission order.
The runtime should normalize completion events so the graph executor does not
need to know whether completion was delivered by polling, notification, or a
hybrid implementation.

## Admission Control

Admission control is the lower-stack mechanism that decides how much work may
enter the active quantum execution system. It is needed because a QPU is a
scarce, high-contention resource. The system cannot allow every submitted job
to immediately consume the same device without bounding concurrency, queue
growth, and walltime risk. At the same time, the QPU should not be reserved for
only one job unless the site policy requires exclusivity. A useful admission
layer lets multiple jobs share a device while still providing predictable
service behavior.

Admission control is QPU-specific because the cost of a job depends on device
characteristics. A request that is cheap on one QPU may be expensive on
another because of qubit count, topology, gate set, shot limits, circuit
duration, calibration state, queue state, provider-side compilation, batching
behavior, and per-job overheads. The admission layer should therefore evaluate
expected quantum load against the target device or device class before a job is
allowed into the active pool.

### Job Classes

Submitted jobs fall into two broad classes.

- Quantum-only jobs request access to the quantum device without a coupled
  classical allocation. They can wait in the quantum admission queue without
  holding unrelated HPC resources.
- Hybrid jobs request both classical resources and quantum access. Once these
  jobs begin, stalled quantum progress can leave classical resources idle while
  the job waits for the QPU. If that waiting is not bounded, the job can overrun
  its walltime allocation.

That distinction matters for prioritization. Hybrid jobs often need stronger
protection because they can tie up both classical and quantum allocations. A
site may choose to prioritize hybrid jobs over quantum-only jobs, or to
reserve part of the quantum capacity for hybrid work, so that expensive
classical allocations do not sit idle behind a long quantum backlog. The
admission policy still needs guardrails, because prioritizing hybrid jobs
without bounding total active quantum load can oversubscribe the QPU and push
completion time into hours.

### Admission Models

Three admission models capture the main policy space.

The unlimited model admits every job immediately. It is useful as a baseline
because it removes admission friction and exposes all work to downstream
schedulers. This can be attractive for workflow-centric systems where the
outer job is not holding scarce resources while it waits. The risk is that
device queues can grow without bound. Immediate activation can hide a large
downstream wait, and the admitted backlog can turn into long completion times
or walltime overruns.

The rate-limited model admits a job only when enough device rate capacity is
available. The job reserves a rate slice derived from device throughput and
site concurrency policy. This keeps the active set small and protects the
device queue from uncontrolled growth. The tradeoff is visible at the
admission boundary: jobs may wait longer before activation, but once admitted
they are more likely to complete within their expected walltime.

The time-credit model admits jobs against a finite shared credit budget. At
admission time, the job reserves a credit budget derived from its expected
quantum-task count and a device baseline, such as baseline circuit depth and
shot count. The model rejects jobs whose estimated credit demand is larger than
the device can support, and delays jobs when the shared credit pool does not
currently have enough available credit. After admission, each quantum task
consumes from the job's remaining credit budget using a device-specific task
cost.

This model acts as a middle ground. It admits more work than strict rate
limiting, but it still applies pressure before the active set becomes
unbounded. The expected behavior is that time-credit admission sits between
the two extremes: it adds more activation delay than unlimited admission, less
activation delay than strict rate limiting, and should reduce completion-time
risk compared with a high-congestion unlimited policy. It can also shift
waiting between scheduler queue and device queue depending on the downstream
scheduler policy. Time-sliced schedulers can make this model more cooperative
by splitting large quantum tasks into smaller slices and returning credits as
slices complete.

### QoS Implications

Admission control defines the envelope inside which downstream scheduling
operates. A strong scheduler cannot fully compensate for an admission policy
that admits too much work into a saturated device. Once the active set is too
large, scheduling can redistribute who waits, but it cannot remove the queueing
pressure created by over-admission.

The policy choice should therefore match the site objective.

- Sites that care about bounded latency, walltime protection, and avoiding
  idle classical allocations should use tighter admission, such as rate-based
  or time-credit control.
- Sites that care about exposing as much work as possible to downstream
  scheduling may choose broader admission, but they must accept deeper queues
  and rely on scheduling policy to enforce fairness or priority.
- Sites with mixed quantum-only and hybrid workloads should account for the
  external cost of waiting. A hybrid job waiting on a QPU may also hold CPUs,
  GPUs, memory, licenses, or node allocations.

Admission control interacts with the higher-level reservation system, such as
SLURM, Flux, or another site resource manager. During job admission, the
reservation layer asks the quantum device or quantum runtime whether the
requested work can be supported. That request must include enough information
for the admission layer to estimate required quantum capacity, such as expected
task count, qubit count, circuit depth, shot count, gate mix, walltime, and
job class.

The admission layer is tied closely to the hardware type because capacity is
derived from device-specific execution behavior. Gate execution times,
measurement time, transfer overheads, shot limits, topology, calibration state,
batching behavior, provider-side compilation, queueing, and per-job overheads
all affect the amount of device capacity a job will consume. After the capacity
estimate is calculated, the admission layer can assign credits, reserve a rate
slice, delay the job until capacity becomes available, or reject the job if the
request exceeds what the device can support.

Admission control also depends on the accuracy of the request. A user may
understate the expected workload and then submit more quantum work than was
reserved. The runtime must therefore track actual consumption against the
admitted budget. Once a job exceeds its reserved credits, rate slice, walltime,
or task limits, the system should be able to throttle it, deprioritize it,
delay additional submissions, or reject additional work according to site
policy.

The opposite error also matters. A user may request more quantum capacity than
the job actually needs. If the work is packed tightly, unused capacity can be
returned quickly or consumed by other jobs. If the work is spread across a long
period of time, the reservation can leave the QPU underutilized while other
jobs wait. Admission control should therefore support accounting and release
mechanisms that recover unused capacity when policy allows, while still
protecting jobs that legitimately require a reserved quantum budget.

## Device Scheduler

The device scheduler is the policy layer closest to the QPU execution queue. It
decides which ready quantum task should occupy the QPU next. For current
devices, a useful mental model is a one-core processor: only one quantum task
can occupy the QPU at a time. The scheduler therefore selects the next quantum
task that is allowed to take the device.

Device scheduling is different from admission control. Admission control limits
how much work is allowed into the active set. The device scheduler decides how
the admitted work is ordered. The scheduler usually cannot make the total
amount of quantum execution time disappear. If the device must execute the same
set of circuits and shots, the aggregate device busy time is mostly fixed by
the workload and the hardware. What the scheduler can control is who waits,
which jobs make progress first, whether priority is respected, and whether
large or small tasks dominate the queue.

### Scheduler Policy Space

Several scheduler families are useful at the device level.

- FIFO dispatches quantum tasks in enqueue order. It is the baseline policy
  because it avoids fairness, priority, and size heuristics.
- Round robin rotates across job queues so that one job does not monopolize
  the QPU when multiple jobs have ready tasks.
- Priority scheduling drains work from higher-priority jobs first. This is
  useful when the site wants explicit QoS classes or urgent jobs.
- Size-aware policies select tasks based on estimated task size. A
  shortest-job-first policy favors small circuits and can reduce latency for
  short work. A longest-job-first policy favors larger circuits when a site
  wants to make large jobs progress earlier.
- Hybrid policies can combine priority with size, such as priority plus
  shortest-job-first or priority plus longest-job-first.
- Urgency-aware policies can update priority from remaining walltime slack.
  This can move waiting upstream into the scheduler queue so that work close to
  its deadline is considered earlier.

These policies implement site behavior rather than universal optimality. A
site dominated by small circuits may prefer a different scheduler than a site
dominated by large circuits. A site that values fairness may choose round robin
even if another policy improves one workload class. A site that values urgent
workflow progress may choose priority or deadline-aware scheduling.

### Shot Slicing And Cooperative Progress

Some quantum tasks are large because they require many shots. A scheduler can
split that work into smaller shot-based slices and requeue the remaining work
between dispatches. This is similar to time slicing on a classical processor:
large tasks can make progress without holding the QPU until all requested shots
complete.

Shot slicing gives the site another fairness mechanism. It can prevent a large
shot-heavy task from blocking every smaller task behind it, and it can let
priority or round-robin policy operate at slice granularity instead of whole
task granularity. The slice size should be tied to a device baseline, such as
baseline shots and baseline circuit depth, so that slices represent a
meaningful amount of QPU work.

This mechanism also interacts with crediting. If a task is split into slices,
credits can be consumed and returned per completed slice rather than only at
whole-task boundaries. That makes long-running quantum work more cooperative,
but it also adds bookkeeping complexity. The scheduler must preserve parent
task identity, result aggregation, priority inheritance, and cancellation
semantics across all slices.

### Scheduler Inputs And Outputs

The device scheduler should operate on task metadata and device state rather
than parsing the quantum payload. Useful inputs include job identity, priority,
estimated runtime, circuit-size metadata, shot count, qubit count, deadline or
walltime slack, remaining credits, queue age, and cancellation state. Device
state can include queue depth, availability, calibration state, and execution
limits.

The scheduler output is a dispatch decision: which task or task slice should
be submitted next to the device. After execution starts, completes, fails, or
is cancelled, lifecycle events feed back into the scheduler so it can update
queue state, credits, fairness accounting, and retry policy.


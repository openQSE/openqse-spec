# openQSE Software Requirements

## Requirements

The requirements start from the application view. An application needs a path
to express work, bind that work to available resources, and receive results.
That path is the application workflow. The runtime must support this workflow
for current single-QPU systems and for future systems with multiple QPUs.

The workflow should not assume that work is always one quantum task or one
local queue. An application may submit a single quantum task, or qtask, a
linear stream, or a dependency graph that mixes classical and quantum
operations. The runtime therefore needs an internal representation that can
track dependencies and release ready work. Later sections call this
representation the runtime graph.

Ready quantum work must be able to target one execution resource or a group of
resources. Later sections call these abstractions Device and Device Mesh. A
Device is one schedulable target. A Device Mesh provides a common view over
several compatible devices so the runtime can place work according to policy.

Applications may also have domain-specific information that is not visible to
the system scheduler. One circuit may need a high-fidelity superconducting
device. Another may be able to run on a simulator or a less busy QPU. The
runtime should support both explicit device binding and policy-driven
placement through a mesh.

The runtime should expose granular interfaces for discovery, admission,
scheduling, telemetry, job lifecycle management, and submission. It should not
hide all decisions behind one opaque submit call. The requirements below group
the current requirement set by category.

### Application Workflow

These requirements define how an application expresses work before the runtime
normalizes it into internal execution structures.

| Req ID | Requirement |
| --- | --- |
| APP-01 | Applications must be able to express work as a single qtask, a linear stream, or a dependency graph. |
| APP-02 | Applications must be able to express dependencies between classical and quantum tasks. |
| APP-03 | Runtime dependencies may include single-path execution and coarse conditional execution resolved while the application is running. |
| APP-04 | Applications must be able to target a single QPU or a set of QPUs without changing the higher-level workload expression. |

### Application Compilation

These requirements cover quantum SDK support, portability boundaries,
co-scheduling, dynamic circuit features, QEC requests, and compilation pass
selection.

| Req ID | Requirement |
| --- | --- |
| APP-05 | It must be possible to write quantum circuit portions of an application in more than one common quantum SDK. |
| APP-06 | Applications can be written with quantum circuits that do not use QPU-specific features. If they are written in this way, they can be run on any supported QPU with only minor changes to scheduling requests. |
| APP-07 | Applications can be written with quantum circuits that use QPU-specific features. If they are written in this way, they are not automatically portable to other types of QPUs. However, they can be written to use QPU-specific features while still using the QPU-independent OpenQSE facilities for writing workflows, scheduling, and enforcing policy. |
| APP-08 | Applications should be able to request QPU and HPC resources and have them scheduled at the same time. |
| APP-09 | When QPU and HPC resources are co-scheduled, the system should support communication between the QPU and HPC components of the application. |
| APP-10 | Applications should be able to use dynamic circuits that include mid-circuit measurements, simple classical processing, and gates conditional on a classical value. |
| APP-11 | Applications should be able to request QEC at a particular logical error rate, and the system should provide this QEC or indicate that it is not possible. |
| APP-12 | Applications should be able to request that specific compilation passes be applied to a quantum circuit before running it. |

### Runtime Representation

These requirements define the internal representation that lets the runtime
track readiness and release schedulable work.

| Req ID | Requirement |
| --- | --- |
| RT-01 | The runtime must normalize supported workload forms into an internal runtime graph. |
| RT-02 | The runtime graph must track dependency readiness and release ready work for scheduling. |

### Device Abstraction

These requirements define the execution-resource abstractions used by the
runtime.

| Req ID | Requirement |
| --- | --- |
| DEV-01 | The runtime must expose one schedulable execution target as a Device. |
| DEV-02 | The runtime must expose compatible sets of devices through a Device Mesh. |
| DEV-03 | A Device Mesh must preserve per-device capabilities, queue state, and telemetry. |

### Discovery

These requirements define the data applications and runtime components need in
order to inspect available execution resources and make placement decisions.
The companion definitions document defines locality and interconnect terms used
here.

| Req ID | Requirement |
| --- | --- |
| DISC-01 | Discovery interfaces must expose Device and Device Mesh identity, type, provider, site, and lifecycle availability state, such as online, offline, degraded, or in maintenance. |
| DISC-02 | Discovery interfaces must expose Device Mesh membership and the aggregate capabilities of the Devices in each mesh. |
| DISC-03 | Discovery interfaces must expose QPU structural capabilities, including qubit count, coupling graph or topology, native gate set, and supported measurement and reset operations. |
| DISC-04 | Discovery interfaces must expose supported payload formats, intermediate representations, dynamic-circuit features, and provider-specific feature constraints. |
| DISC-05 | Discovery interfaces must expose per-task and per-submission execution limits, including maximum shot counts, circuit-size limits, batching constraints, and provider or site submission limits. |
| DISC-06 | Discovery interfaces must expose QPU timing data, including T1, T2, gate duration, measurement duration, and reset duration when those values are available. |
| DISC-07 | Discovery interfaces must expose freshness and provenance metadata for timing, calibration, telemetry, queue-state, capacity, and policy data. |
| DISC-08 | Discovery interfaces must expose physical quality metrics, including per-qubit, per-gate, and readout error rates or fidelity estimates when those values are available. |
| DISC-09 | Discovery interfaces must expose QEC and logical-resource capabilities, including logical qubit availability, supported code families, code distance options, and logical error-rate estimates when those values are available. |
| DISC-10 | Discovery interfaces must expose queue state, including queued task count, active task count, and estimated wait time when the provider or site can report those values. |
| DISC-11 | Discovery interfaces must expose policy-specific load, capacity, accounting, and cost indicators, including remaining admission credits, available rate capacity, active-job limits, active-task limits, credit cost models, rate weights, and allocation limits when site policy defines those values. |
| DISC-12 | Discovery interfaces must expose QPU-to-HPC locality and access information relevant to hybrid workflows, including reachable HPC partitions, gateway or control services, expected round-trip latency, data path, and direct-submission support when those values are available. |
| DISC-13 | Discovery interfaces must expose QPU-to-QPU connectivity and communication constraints relevant to distributed quantum workflows, including connected QPUs, link type, entanglement-distribution support, link fidelity, and link availability when those values are available. |
| DISC-14 | Discovery interfaces must expose available routing and scheduling policy options, including default distribution policies, supported placement hints, and site policy constraints. |

### Scheduling

These requirements separate scheduling concerns across the system,
application, and device layers. They also define how work is routed across the
QPU set granted to a running application.

| Req ID | Requirement |
| --- | --- |
| SCHED-01 | The system must support system-level scheduling before the application starts. |
| SCHED-02 | The system must provide an application-facing mechanism to route qtasks across the QPUs granted to a running application. |
| SCHED-03 | Applications must be able to configure how qtasks are distributed across granted QPUs. |
| SCHED-04 | Application-level routing controls must support explicit device selection, placement hints, and distribution-policy selection. |
| SCHED-05 | The system must provide configurable default distribution policies for routing qtasks across granted QPUs when an application does not provide a routing configuration. |
| SCHED-06 | Application-level routing must operate within the application's granted QPU set and respect site policy constraints. |
| SCHED-07 | The system must support device-level scheduling before accepted tasks are submitted for execution. |
| SCHED-08 | Scheduling must remain separate from lower-level provider job submission. |

### Policy

These requirements keep policy decisions replaceable at each layer.

| Req ID | Requirement |
| --- | --- |
| POL-01 | System-level admission, application-level placement, and device-level scheduling policies must be replaceable independently. |
| POL-02 | Sites must be able to tune policy at one layer without changing the rest of the runtime stack. |

### Admission

These requirements define how the system controls access before quantum
resources are granted to a job.

| Req ID | Requirement |
| --- | --- |
| ADM-01 | The system must support admission control before quantum resources are granted to a job. |
| ADM-02 | Admission control must support pluggable policy implementations. |
| ADM-03 | Admission control must support unlimited, rate-based, and credit-based policies. |
| ADM-04 | Sites must be able to add site-specific admission policies. |
| ADM-05 | Admission policies must support quality of service, fairness, allocation limits, and device-specific cost models. |

### Job Lifecycle

These requirements define provider-neutral operations for submitted work.

| Req ID | Requirement |
| --- | --- |
| LIFE-01 | The system must expose provider-neutral operations to submit work. |
| LIFE-02 | The system must expose provider-neutral operations to cancel work. |
| LIFE-03 | The system must expose provider-neutral operations to query status and retrieve results. |
| LIFE-04 | The system must expose provider-neutral operations to inspect execution metadata. |

### Telemetry

These requirements define how runtime and device-state information is exposed
and consumed.

| Req ID | Requirement |
| --- | --- |
| TLM-01 | The system must expose telemetry and device-state data through provider-neutral interfaces. |
| TLM-02 | Telemetry must support application scheduling decisions and runtime policy decisions. |
| TLM-03 | Telemetry must support monitoring, accounting, provenance tracking, and telemetry collection services. |

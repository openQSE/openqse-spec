# openQSE Definitions

## Table Of Contents

| Title |
| --- |
| [Timing Data And Metadata](#timing-data-and-metadata) |
| [Locality And Interconnect](#locality-and-interconnect) |
| [QPU-to-HPC Locality](#qpu-to-hpc-locality) |
| [QPU-to-QPU Interconnect](#qpu-to-qpu-interconnect) |

## Timing Data And Metadata

Timing data is the set of measured or provider-reported timing values for a
QPU. These values describe how long relevant physical operations take. Common
examples include T1, T2, one-qubit gate duration, two-qubit gate duration,
measurement duration, and reset duration.

```text
T1: 84 us
T2: 61 us
single_qubit_gate_duration: 35 ns
two_qubit_gate_duration: 240 ns
measurement_duration: 900 ns
reset_duration: 1.2 us
```

Timing metadata describes the context for timing values. It can identify where
the values came from, when they were measured, how long they should be treated
as valid, which device revision or calibration run produced them, and whether
they were measured directly or reported by a provider.

```text
source: provider-calibration-api
measured_at: 2026-06-25T10:15:00Z
valid_until: 2026-06-25T16:15:00Z
device_revision: iqm-20q-r3
confidence: provider-reported
```

The timing value and its metadata answer different questions. Timing data says
what the operation duration or coherence time is. Timing metadata says whether
that value is fresh, where it came from, and what device or calibration state
it applies to.

## Locality And Interconnect

This section defines locality and interconnect terms used across openQSE.

### QPU-to-HPC Locality

QPU-to-HPC locality describes where a QPU sits relative to the classical
resources that drive it, compile for it, or exchange data with it. Locality is
not only physical distance. It can also describe which HPC partitions can reach
the QPU, whether access goes through a gateway service, what data path is used,
and the expected latency between an HPC job and the QPU control or submission
interface.

For example, one QPU may be attached to an HPC system through a site-private
network and reachable from a specific partition. Another QPU may be available
only through a remote provider API. A hybrid application that runs repeated
CPU, GPU, and QPU feedback steps can use this information to prefer the QPU
with lower latency and a direct site-controlled access path.

```text
qpu_id: ornl-iqm-20q
local_hpc_partitions: ["frontier-qpu"]
access_nodes: ["qpu-gateway01"]
estimated_round_trip_latency_ms: 2
data_path: "site-private-network"
supports_direct_hpc_submission: true
```

The runtime can use this information when choosing among compatible QPUs. An
application may also use it when requesting resources for a workflow that
depends on fast classical and quantum feedback.

### QPU-to-QPU Interconnect

QPU-to-QPU interconnect describes the communication path between quantum
devices. This information matters when distributed quantum workflows are in
scope. It does not imply that all Device Meshes support distributed quantum
execution.

Interconnect discovery can identify which QPUs are connected, the link type,
whether the link supports entanglement distribution, the estimated link
fidelity, and whether the link is currently available. The exact fields depend
on the hardware and provider.

```text
qpu_id: qpu-a
connected_qpus: ["qpu-b"]
connection_type: "photonic-link"
supports_entanglement_distribution: true
estimated_link_fidelity: 0.82
link_state: "available"
```

The runtime can use QPU-to-QPU interconnect information to decide whether a
distributed quantum workflow can be placed on a set of QPUs. If the workflow
only needs independent task placement across multiple QPUs, this information
may not be required.

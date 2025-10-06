# Workflow

## Acronyms

| Acronym | Meaning                    |
|---------|--------------------------  |
| **RMS**     | Resource Management System <br/> E.g., SLURM, PBS |
| **WMS**     | Workload Management System <br/> E.g., Nextflow, Apache Airflow|
| **QPM**      | Quantum Platform Manager<br/>This is a common API supported by all vendors   |
| **HYBAPP** | Hybrid Application intermingles CPU,GPU and QPU instructions |
| **RMSc**    | Resource Management Controller |
| **cRMSd**   | Resource Management Daemon for classical resources |
| **qRMSd**   | Resource Management Daemon for quantum resources |
| **QPMd**    | Quantum Platform Manager Daemon.<br/>The vendor specific implementation of the QPM API |
| **QCL**    | Quantum Control Layer.<br/> Controls pulse generation |
| **QPU**    | Quantum Processing Unit housing the actual qubits |
| **SR**    | Syndrome reader. The layer which reads the ancilla qubits |
| **DEC**    | Decoder layer. Implements the QEC decoding algorithm |
| **QECr**    | Quantum Error Correction runtime layer |

## Integration Models

There are several high-level models for integrating high-performance
computing (HPC) and quantum computing (QC). The following list highlights
the most common approaches, though it is not exhaustive:

* **Tight Integration Model** – HPC and QC resources are allocated
 together within a single job, enabling them to be coordinated
 simultaneously. This approach supports fine-grained interactions and can
 reduce overhead for hybrid applications.

* **Loose Integration Model** – HPC and QC resources are allocated
 independently and connected through a workflow management system. This
 model provides flexibility and is well suited to batch-style workloads,
 but coordination happens at a coarser granularity.

* **Realtime Integration Model** – Classical resources are used for
 operations that must complete within the coherence time of qubits, such
 as quantum error correction (QEC) or feedback-based control. Realtime
 integration does not typically stand on its own; instead, it operates
 within either the tight or loose integration models. For example, a
 tightly integrated job may include low-latency classical feedback loops,
 while a loosely integrated workflow may still rely on realtime
 correction at the device-control layer.

### Tight Integration Model with Simultaneous Resource Allocation

Simultaneous resource allocation refers to allocating both HPC and QC
resources concurrently.

```mermaid

%%{init: {
  "theme": "base",
  "themeVariables": {
	"actorTextColor": "#000",
	"noteBkgColor": "#00FFFF"
  },
  "sequence": {
	"diagramMarginX": 50,
	"diagramMarginY": 10,
	"boxTextMargin": 5,
	"noteMargin": 10,
	"messageMargin": 35,
	"mirrorActors": true,
	"noteAlign": "left"
  }
}}%%

sequenceDiagram
	participant HYBAPP
	participant RMSc
	participant cRMSd
	participant qRMSd
	participant QPMd

	HYBAPP->>RMSc: Request Resources
	Note over HYBAPP,RMSc:+ classical<br/>-- number of nodes<br/>-- wall time<br/>+ quantum<br/>-- resource type and capabilities<br/>-- total number of circuits expected<br/>-- number of shots per circuit<br/>-- maximum size of circuit<br/>-- maximum depth of circuit
	RMSc->>cRMSd: Request classical resource
	cRMSd->>RMSc: Classical resource available
	RMSc->>qRMSd: Request quantum resource
	qRMSd->>QPMd: Determine availability
	Note over qRMSd,QPMd: Quantum resource has available<br/>capacity
	QPMd->>qRMSd: Capacity Available
	qRMSd->>RMSc: Quantum resource available
	RMSc->>HYBAPP: Resource available. Run Application
	rect rgb(100, 255, 100)
	Note over HYBAPP,QPMd: concurrent classical and quantum work
	HYBAPP->>HYBAPP: Run classical workload
	HYBAPP->>QPMd: Run quantum workload
	end
```

### Loose Integration Model with Interleaved Resource Allocation

Interleaved resource allocation refers to allocating HPC and QC
resources independently.

```mermaid

%%{init: {
  "theme": "base",
  "themeVariables": {
	"actorTextColor": "#000",
	"noteBkgColor": "#00FFFF"
  },
  "sequence": {
	"diagramMarginX": 50,
	"diagramMarginY": 10,
	"boxTextMargin": 5,
	"noteMargin": 10,
	"messageMargin": 35,
	"mirrorActors": true,
	"noteAlign": "left"
  }
}}%%

sequenceDiagram
	participant HYBAPP
	participant WMS
	participant RMSc
	participant cRMSd
	participant qRMSd
	participant QPMd

	HYBAPP->>WMS: Describe application in WMS language
	Note over HYBAPP,WMS: Application describes the different steps.<br/>For example, it can have classical pre-processing<br/>steps, followed by quantum steps, <br/>then a set of classical post-processing steps
	loop repeat until done
	Note over HYBAPP,QPMd: Classical pre-processing
	WMS->>RMSc: request Classical resource
	RMSc->>cRMSd: Are classical resource available?
	cRMSd->>RMSc: Classical resource available
	note over WMS,RMSc: Start classical step on classical nodes
	RMSc->>WMS: Classical step completed
	RMSc->>RMSc: Release HPC resources
	WMS->>WMS: Collect results
	Note over HYBAPP,QPMd: Quantum workload. Use results from previous step
	WMS->>RMSc: Request quantum resource
	RMSc->>qRMSd: Are quantum resources available?
	qRMSd->>RMSc: Quantum resources available
	Note over WMS,RMSc: Start quantum step on quantum resource
	RMSc->>WMS: Quantum step completed
	RMSc->>RMSc: Release QC resources
	WMS->>WMS: Collect results
	Note over HYBAPP,QPMd: Classical post-processing. Use results from previous step
	WMS->>RMSc: Request classical resource
	RMSc->>cRMSd: Are classical resource available?
	cRMSd->>RMSc: Classical resource available
	Note over WMS,RMSc: Start classical step on classical nodes
	RMSc->>WMS: classical step completed
	RMSc->>RMSc: Release HPC resources
	WMS->>WMS: Collect results
	end
	WMS->>HYBAPP: Final results
```

### Realtime Intgration Model

The Realtime Integration model primarily focuses on Quantum Error Correction (QEC).
In this model, once the quantum program is submitted for execution, QEC decoding
happens without involving the hybrid application. The final error corrected results
are return to the hybrid application.

This model can run within both the tight and loose integration model, since the
all the software layers involved in QEC is lower in the stack, under the QPMd.

```mermaid

%%{init: {
	"theme": "base",
	"themeVariables": {
	"actorTextColor": "#000",
	"noteBkgColor": "#00FFFF"
  },
  "sequence": {
	"diagramMarginX": 50,
	"diagramMarginY": 10,
	"boxTextMargin": 5,
	"noteMargin": 10,
	"messageMargin": 35,
	"mirrorActors": true,
	"noteAlign": "left"
  }
}}%%

sequenceDiagram
	participant HYBAPP
	participant QPMd
	participant QCL
	participant QPU
	participant DEC
	participant QECr

	%% Submission
	HYBAPP->>QPMd: Submit hybrid quantum program
	QPMd->>QCL: Send compiled pulse schedule
	QCL->>QPU: Apply gate/pulse operations

	%% Ancilla measurement / syndrome extraction
	Note over QCL,QPU: Ancilla qubits entangled <br/>with data qubits
	QCL->>QPU: Apply measurement pulses to ancillas
	QPU->>QCL: Return ancilla measurement signals
	QCL->>DEC: Forward syndromes

	%% Decoding
	DEC->>DEC: Compute likely error pattern

	%% Correction application
	alt Active correction
		DEC->>QCL: Send physical correction instructions
		QCL->>QPU: Apply correction pulses
	else Pauli-frame update
		DEC->>QECr: Update classical Pauli frame
	end

	%% Continue execution
	QCL->>QPU: Continue remaining gate operations
	QCL->>QPU: Final data qubit measurement
	QPU->>QCL: Return measurement results

	%% Post-process Pauli frame
	alt Pauli-frame update
		QECr->>QECr: Apply Pauli-frame corrections<br/> to measurement results
	end

	QECr->>QPMd: Return final logical output
	QPMd->>HYBAPP: Deliver corrected logical result
```

### Proposed Runtime Layer

The Quantum Platform Manager API is intended to abstract the Quantum
resource interface. Each hardware provider implements the QPM API, shown
in the sequence diagrams as QPMd. However, it is possible for the
application to have access to multiple quantum resources. A higher level
abstraction which allows the application to manage the multiple quantum
resources is required. This runtime layer can ensure that all resources
are utilized efficiently, manage the quantum program transformations,
apply post processing on results and handle errors or events which are
generated by the underlying quantum resource.

```mermaid

%%{init: {
  "theme": "base",
  "themeVariables": {
	"actorTextColor": "#000",
	"noteBkgColor": "#00FFFF"
  },
  "sequence": {
	"diagramMarginX": 50,
	"diagramMarginY": 10,
	"boxTextMargin": 5,
	"noteMargin": 10,
	"messageMargin": 35,
	"mirrorActors": true,
	"noteAlign": "left"
  }
}}%%

sequenceDiagram
	participant HYBAPP
	participant Runtime
	participant Runtime-Env
	participant Tool-Pipeline
	participant RMSc
	participant cRMSd
	participant qRMSd
	participant QPMd

	Note over HYBAPP,QPMd: Request resources
	Note over HYBAPP,QPMd: concurrent classical and quantum work
	HYBAPP->>Runtime: Query available quantum devices
	Runtime->>Runtime-Env: Read environment variables
	Runtime->>HYBAPP: Return result
	HYBAPP->>Runtime: Add devices to a mesh construct
	HYBAPP->>Runtime: Configure mesh construct
	HYBAPP->>Runtime: Query available tools
	HYBAPP->>Runtime: configure tool pipeline
	HYBAPP->>HYBAPP: Run classical workload
	rect rgb(100, 255, 100)
	HYBAPP->>Runtime: Run quantum workload
	Runtime->>Runtime: Select device to use for workload
	Runtime->>Tool-Pipeline: apply tool-pipeline on the quantum workload
	Runtime->>+QPMd: Run quantum workload
	QPMd->>-Runtime: Workload completed
	Runtime->>Tool-Pipeline: Run quantum workload results through tool-pipeline
	Runtime->>HYBAPP: Report result
	end
```





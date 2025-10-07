# Reservation Flow

## Acronyms

| Acronym | Meaning                    |
|---------|--------------------------  |
| **RMS**     | Resource Management System <br/> E.g., SLURM, PBS |
| **WMS**     | Workload Management System <br/> E.g., Nextflow, Apache Airflow|
| **SLS**     | Second-Level Scheduler     |
| **QPM**      | Quantum Platform Manager<br/>This is a common API supported by all vendors   |
| **HYBAPP** | Hybrid Application intermingles CPU,GPU and QPU instructions |
| **RMSc**    | Resource Management Controller |
| **cRMSd**   | Resource Management Daemon for classical resources |
| **qRMSd**   | Resource Management Daemon for quantum resources |
| **QPMd**    | Quantum Platform Manager Daemon.<br/>The vendor specific implementation of the QPM API |

## Need for a Credit System

In a hybrid HPC/quantum environment, multiple jobs may attempt to share
the same quantum resource at the same time. Unlike classical systems, a
quantum processor can only execute a limited number of circuits per unit
of time, and the execution time of each circuit depends on its qubit
count, gate depth, and number of shots. This creates a finite throughput
budget that must be managed carefully to ensure fairness, prevent
overload, and guarantee that each accepted job can complete within its
declared walltime.

A credit system provides a unifying abstraction to manage this constraint.
By defining a baseline circuit and expressing the machine’s throughput in
terms of credits per second, the scheduler can:

1. **Normalize workloads of different sizes** – jobs with larger or
   smaller circuits can be scaled relative to the baseline, giving each
   circuit an equivalent “credit cost.”
2. **Enforce resource guarantees** – jobs are admitted only if sufficient
   credits per second remain available, ensuring the quantum device is not
   oversubscribed.
3. **Translate job metadata into runtime guarantees** – the credit system
   allows the scheduler to estimate a job’s achievable rate and quantum
   walltime, and communicate that to the top-level scheduler for
   negotiation.
4. **Maximize utilization** – by admitting multiple jobs up to the
   throughput limit, the quantum resource remains busy while still
   respecting per-job constraints.

This approach makes the quantum resource appear as a rate-limited service
with predictable behavior. Jobs consume credits as they submit tasks, and
when credits are exhausted they must wait or queue until more become
available. This ensures that every job progresses at a fair rate, and that
the overall system remains stable and efficient.

## Reservation Credit System Negotiation

### Credit Rate Available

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
	participant RMS
	participant SLS
	participant QPM

	RMS->>SLS: Quantum Task (QT)<br/>Metadata
	SLS->>QPM: Calculate total<br/>QT time
	QPM->>SLS: QT time
	SLS->>SLS: Calculate available<br/>rate
	SLS->>SLS: Calculate new quatnum<br/>walltime
	SLS->>RMS: return quantum walltime
	RMS->>RMS: Decline new quantum walltime
	RMS->>SLS: Propose acceptable quantum walltime
	SLS->>SLS: Cache hybrid job<br/>information
	SLS->>SLS: Calculate rate required and reserve
	Note over RMS,QPM: SLS monitors rate until available
	SLS->>RMS: Rate available<br/>for hybrid job
	RMS->>SLS: Submit hybrid job
```

### Credit Rate Not Available

```mermaid

%%{init: {
  "theme": "base",
  "themeVariables": {
	"actorTextColor": "#000",
	"noteBkgColor": "#eee"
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
	participant RMS
	participant SLS
	participant QPM

	RMS->>SLS: Query Availability<br/>Quantum Task (QT)<br/>Metadata
	SLS->>QPM: Calculate total<br/>QT time
	QPM->>SLS: QT time
	SLS->>SLS: Calculate available rate<br/>based on current load
	SLS->>SLS: Calculate new quantum<br/>walltime
	SLS->>RMS: return quantum walltime
	RMS->>RMS: Accept new walltime
	RMS->>SLS: Submit hybrid job
```


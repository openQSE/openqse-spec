# Workflow

## Acronyms

| Acronym        | Meaning                                                      |
| -------------- | ------------------------------------------------------------ |
| **User**       | User script requesting resources. E.g., SLURM sbatch script  |
| **RMS**        | Resource Management System <br/> E.g., SLURM, PBS            |
| **HybApp**     | Hybrid Application intermingles CPU,GPU and QPU instructions |
| **MiddleWare** | Quantum/HPC software stack                                   |
| **QCRes**      | Quantum Computing Resource                                   |

## Quantum Computing Resource Interaction

The below diagram highlights a set of high-level interfaces a quantum
computing resource needs to expose.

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
	participant User
	participant RMS as Resource Management<br/>System (RMS)
	participant HybApp as Hybrid<br />Application (HybApp)
	participant MiddleWare
	participant QCRes as Quantum Computing<br />Resource (QCRes)


	User->>RMS: Reserve Quantum Computing Resources (QCR)
	rect rgb(100, 255, 100)
	RMS->>+QCRes: Query device information
	QCRes->>-RMS: Device information
	end
	rect rgb(100, 255, 100)
	RMS->>+QCRes: Estimate resource for quantum workload
	QCRes->>-RMS: Resource estimate
	end
	rect rgb(100, 255, 100)
	RMS->>QCRes: Is accessible?
	QCRes->>RMS: True
	end
	rect rgb(100, 255, 100)
	RMS->>QCRes: Acquire resource
	QCRes->>RMS: Resource acquired
	end
	RMS->>HybApp: Run
	HybApp->>HybApp: Classical computation
	HybApp->>MiddleWare: Submit quantum program
	MiddleWare->>MiddleWare: Preprocess quantum task
	rect rgb(100, 255, 255)
	MiddleWare->>QCRes: Submit quantum program in canonical format
	QCRes->>MiddleWare: quantum program ID (QPID)
	end
	rect rgb(100, 255, 255)
	MiddleWare->>QCRes: Check quantum program status given QPID
	QCRes->>MiddleWare: Quantum program status
	end
	rect rgb(100, 255, 255)
	QCRes->>MiddleWare: Notification complete with results
	end
	HybApp->>MiddleWare: End task
	rect rgb(100, 255, 255)
	MiddleWare->>QCRes: end task given QPID
	QCRes->>MiddleWare: Task ended. Results are provided
	end
	rect rgb(100, 255, 100)
	RMS->>QCRes: Release resource
	QCRes->>RMS: Resource released
	end
```

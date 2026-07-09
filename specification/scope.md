### The Open QHPC Software Ecosystem (openQSE) Initiative Scope

Open Quantum-HPC Software Ecosystem (openQSE) is developing an open,
modular ecosystem to define specifications that enable seamless
integration between high-performance computing (HPC) and quantum computing
through interoperable, vendor-neutral technologies. By bringing together
leaders from industry, academia, and research, openQSE seeks to establish
a community-driven foundation for the next generation of quantum–HPC
software.

The scope of the openQSE is defined through four representative use cases
that characterize how HPC resources interact with quantum computing
resources (QCRs). The software entities the openQSE specifies will need to
work seamlessly across these use cases.

```mermaid
flowchart LR
    subgraph DataCenter["Data Center"]
        lcHPC["Leadership Class HPC"]
        subgraph QCHPCEnclosure[" "]
            CloseHPC["Quantum-Oriented HPC"]

            subgraph OnPremQC["On-Prem QC Resource"]
                QEC["Real-time Compute"]
                ControlElectronics["Control Electronics"]
                OnPremQCPhys["Quantum Computer"]
            end
        end
    end

    subgraph CloudQC["Cloud QC Resource"]
        C_QEC["Real-time Compute"]
        ControlElectronics2["Control Electronics"]
        CloudQCPhys["Quantum Computer"]
    end

    CloudGateway["Cloud Gateway"]

    %% Relationships (use cases)
    lcHPC <-->|Use Case 1| OnPremQC
    lcHPC <-->|Use Case 2| CloseHPC <--> OnPremQC
    CloseHPC <-->|Use Case 3| OnPremQC
    lcHPC <-->|Use Case 4| CloudGateway <--> CloudQC
    QEC<-->ControlElectronics<-->OnPremQCPhys
    C_QEC<-->ControlElectronics2<-->CloudQCPhys

    %% linkStyle <index> stroke:<color>,stroke-width:<width>
    linkStyle 0 stroke:#ff0000,stroke-width:2px;
    linkStyle 1 stroke:#00aa00,stroke-width:2px;
    linkStyle 2 stroke:#00aa00,stroke-width:2px;
    linkStyle 3 stroke:#0000aa,stroke-width:2px;
    linkStyle 4 stroke:#775500,stroke-width:2px;
    linkStyle 5 stroke:#775500,stroke-width:2px;

    %% Define the style for the subgraph box
    classDef hybrid fill:#f0f9ff,stroke:#0077b6,stroke-width:2px,font-weight:bold;
    classDef enclosure fill:#91f9ff,stroke:#000000,stroke-width:2px,font-weight:bold;

    %% Apply that style to the subgraph
    class DataCenter hybrid;
    class QCHPCEnclosure enclosure;
```

**Use Case 1 – [Leadership-Class HPC](term/leadership_class_hpc.md) to [Quantum Computing Resource](term/quantum_computing_resource.md)**

A leadership-class HPC system (e.g., Frontier) directly interacts with an
on-prem quantum computing resource. This represents the simplest hybrid
configuration, where the large-scale HPC job offloads specific quantum
workloads to the QCR and retrieves results. The focus of this case is
establishing the core mechanisms for quantum resource acquisition,
execution, and result retrieval from an HPC environment.

**Use Case 2 – Leadership-Class and [Quantum-Oriented HPC](term/quantum_oriented_hpc.md) Integration**

In this configuration, both the leadership-class HPC and a smaller, nearby
HPC system (the “Quantum-Oriented HPC”) participate in the workflow. The
leadership-class HPC performs large-scale simulation and orchestration,
while the quantum-oriented HPC manages interaction with the QCR. This
model captures hybrid workflows where the quantum-oriented HPC provides
the lower-latency required for iterative quantum-classical algorithms such
as VQE.

**Use Case 3 – Quantum-Oriented HPC to Quantum Resource**

Here, only the quantum-oriented HPC resources are used in coordination
with the on-prem quantum system. This is a tighter, more localized
deployment where the classical and quantum workloads are closely
integrated.

**Use Case 4 – HPC to Cloud Quantum Resource**

In this scenario, an HPC application offloads quantum tasks to a
cloud-hosted quantum resource through a gateway interface. The cloud
provider is responsible for defining their own APIs. Vendors wishing to
enable seamless integration with HPC can do so by implementing a
compatibility layer that conforms to the openQSE-defined interfaces.

These four use cases define the operational boundaries of the openQSE,
covering on-prem, and cloud-based integrations, and provide a structured
foundation for building, testing, and evolving the necessary software
infrastructure.  In all these use cases, the QCR inherently includes the
[real-time compute](term/realtime_compute.md) component, which enables
time-critical operations such as syndrome measurement and branching, which
is required for the transition toward the era of fault-tolerant quantum
computing.


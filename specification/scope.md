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

### Workflow Perspectives

#### Identity Management and Security

```mermaid
flowchart LR
    subgraph IdentityProviders["Identity Providers"]
        trusted_IDP["DOE IDP Authority"]
        site_internal_IDP["Site-Internal IDP"]
        subgraph PublicIDP["Public Identiy Providers"]
            globus["Globus"]
            google["Google"]
        end
        subgraph DOEIDP["DOE Identiy Providers"]
            sfapi["Superfacility API"]
            amSC["American Science Cloud"]
        end
    end

    subgraph DOEDataCenter["DOE Data Center"]
        doe_data_center_gateway["Gateway"]
        doe_qc_resource["DOE QC Resource"]
    end

    subgraph ExternalDataCenter["External Data Center"]
        external_data_center_gateway["Gateway"]
        external_qc_resource["External QC Resource"]
    end

    %% Security (internal) Relationships
    trusted_IDP       -->|Vets/Approves| PublicIDP
    trusted_IDP       -->|Delegates Membership| sfapi
    trusted_IDP       -->|Delegates Membership| amSC
    site_internal_IDP -->|Authenticates| sfapi
    site_internal_IDP -->|Authenticates| amSC

    %% 
    PublicIDP         -->|Provides Public Credentials| doe_data_center_gateway
    DOEIDP            -->|Provides Public Credentials| doe_data_center_gateway
    PublicIDP         -->|Provides Public Credentials| external_data_center_gateway
    DOEIDP            -->|Provides Public Credentials| external_data_center_gateway
    site_internal_IDP -->|Provides Internal Credentials| doe_data_center_gateway

    %% 
    doe_data_center_gateway      -->|Executes Workload| doe_qc_resource
    external_data_center_gateway -->|Executes Workload| external_qc_resource

    %% linkStyle <index> stroke:<color>,stroke-width:<width>
    linkStyle 0  stroke:#ff0000,stroke-width:2px;
    linkStyle 1  stroke:#00aa00,stroke-width:2px;
    linkStyle 2  stroke:#00aa00,stroke-width:2px;
    linkStyle 3  stroke:#00aa00,stroke-width:2px;
    linkStyle 4  stroke:#00aa00,stroke-width:2px;
    linkStyle 5  stroke:#0000aa,stroke-width:2px;
    linkStyle 6  stroke:#0000aa,stroke-width:2px;
    linkStyle 7  stroke:#0000aa,stroke-width:2px;
    linkStyle 8  stroke:#0000aa,stroke-width:2px;
    linkStyle 9  stroke:#775500,stroke-width:2px;

    %% Define the style for the subgraph box
    classDef hybrid fill:#f0f9ff,stroke:#0077b6,stroke-width:2px,font-weight:bold;
    classDef enclosure fill:#afd7f2,stroke:#000000,stroke-width:2px,font-weight:bold;
    classDef compute fill:#96ce8a,stroke:#284322,stroke-width:2px,font-weight:bold;

    %% Apply that style to the subgraph
    class IdentityProviders hybrid;
    class PublicIDP enclosure;
    class DOEIDP enclosure;
    class DOEDataCenter compute;
    class ExternalDataCenter compute;
```

#### Resource Management and Policy

```mermaid
flowchart LR

    subgraph QuantumResource["Quantum Resource"]
        qc_ondemand["On-demand Quantum"]
        qc_long_independent["Long-running, independent"]
        qc_hybrid_classical["Hybrid quantum/classical"]
    end

    subgraph TraditionalHPC["Classical HPC Resource"]
        reservation["Reservation"]
        batch["Batch Queue"]
        preemtible_queue["Preemptible HPC Queue"]
        realtime["Real-time / High-availability Queue"]
    end

    subgraph CloudHPC["Cloud-Like Data Center"]
        gateways["Service Gateways"]
        monitoring["Monitoring"]
    end

    batch        --> |Job Executes Quantum Kernel| qc_ondemand
    linkStyle 0  stroke:#0000aa,stroke-width:2px;

    reservation <--> |Concurrent Classical + Quantum Kernels| qc_hybrid_classical
    linkStyle 1  stroke:#ff0000,stroke-width:2px;

    qc_long_independent --> |Quantum pull in classical resource| preemtible_queue
    linkStyle 2  stroke:#00aa00,stroke-width:2px;

    qc_long_independent --> |Quantum pull in classical resource| realtime
    linkStyle 3  stroke:#00aa00,stroke-width:2px;

    QuantumResource <--> |Monitoring/Accounting| monitoring
    linkStyle 4  stroke:#775500,stroke-width:2px;

    QuantumResource <--> |Proxy| gateways
    linkStyle 5  stroke:#775500,stroke-width:4px;

    TraditionalHPC  <--> |Proxy| gateways
    linkStyle 6  stroke:#775500,stroke-width:4px;

    classDef quantum fill:#b97aff,stroke:#6022a6,stroke-width:2px,font-weight:bold;
    classDef cloud fill:#fefc92,stroke:#898848,stroke-width:2px,font-weight:bold;
    classDef hpc fill:#96ce8a,stroke:#284322,stroke-width:2px,font-weight:bold;

    class QuantumResource quantum;
    class TraditionalHPC hpc;
    class CloudHPC cloud;
```


#### Workflow Management and Resource Coupling

```mermaid
flowchart LR
    subgraph QuantumResource["Quantum Resource"]
        qc_gateway["QC Gateway"]
        qc_resouce["QC Resouce"]

        qc_gateway <-->|Real-time Control| qc_resouce
        linkStyle 0  stroke:#ff0000,stroke-width:2px;
    end


    subgraph ClassicalCompute["Classical HPC Resource"]
        subgraph WorkflowNode["Workflow Node"]
            workflow_manager["Workflow Orchstrator"]
            resource_manager["Resource Manager"]
            xaas["X as a Service"]
        end
        subgraph ComputeNode["Compute Node"]
            job
            worker
            results
        end

        workflow_manager --> |task| resource_manager --> |queue| job
        linkStyle 1  stroke:#00aa00,stroke-width:2px;
        linkStyle 2  stroke:#00aa00,stroke-width:2px;

        job --> |writes| results --> |retrieves| workflow_manager
        linkStyle 3  stroke:#00aa00,stroke-width:2px;
        linkStyle 4  stroke:#00aa00,stroke-width:2px;

        workflow_manager --> |manages| xaas <--> |pool| worker
        linkStyle 5  stroke:#ff0000,stroke-width:2px;
        linkStyle 6  stroke:#ff0000,stroke-width:2px;
    end


    subgraph Border["Data Center Border"]
        dmz["Science DMZ"]
        firewall["Firewall"]
    end

    subgraph User["User's Locus of Control"]
        facilityUser["User at DOE or Partner Facility"]
        generalUser["User Outside of DOE or Partner Facility"]
    end

    facilityUser --> dmz --> WorkflowNode
    linkStyle 7  stroke:#0000aa,stroke-width:2px;
    linkStyle 8  stroke:#0000aa,stroke-width:2px;

    generalUser --> firewall --> WorkflowNode
    linkStyle 9  stroke:#0000aa,stroke-width:2px;
    linkStyle 10 stroke:#0000aa,stroke-width:2px;

    worker <--> | Sync API |qc_gateway
    linkStyle 11 stroke:#ff0000,stroke-width:2px;

    job <--> | Async API | qc_gateway
    linkStyle 12 stroke:#00aa00,stroke-width:2px;

    workflow_manager <--> |Monitor / Manage Resources | QuantumResource
    linkStyle 13 stroke:#775500,stroke-width:2px;

    IDMS["Identity Management and Security"]
    IDMS --> Border

    RMP["Resource Management and Policy"]
    RMP --> WorkflowNode


    classDef hpc fill:#caffd8,stroke:#284322,stroke-width:2px,font-weight:bold;
    classDef hpcNode fill:#96ce8a,stroke:#284322,stroke-width:2px,font-weight:bold;
    classDef cloud fill:#fefc92,stroke:#898848,stroke-width:2px,font-weight:regular;
    classDef quantum fill:#b97aff,stroke:#6022a6,stroke-width:2px,font-weight:bold;

    classDef dcBorder fill:#f0f9ff,stroke:#0077b6,stroke-width:2px,font-weight:bold;
    classDef dcbElement fill:#afd7f2,stroke:#000000,stroke-width:2px,font-weight:regular;

    class ClassicalCompute hpc;
    class WorkflowNode hpcNode;
    class ComputeNode hpcNode;
    class QuantumResource quantum;
    class Border dcBorder;
    class dmz dcbElement;
    class firewall dcbElement;
    class User dcBorder;
    class facilityUser dcbElement;
    class generalUser cloud;
```

### Example Use Cases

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


---
name: Open QHPC Software Ecosystem (openQSE)
about: This form is for new software projects that like to join HPSF.
title: "Project Proposal"
labels: Project Proposal
assignees: ''

---

### 1. Name of Project

Open Quantum-HPC Software Ecosystem (openQSE)

### 2. Project Description

Open Quantum-HPC Software Ecosystem (openQSE) is an open, community driven
initiative to define HPC-QC software specifications that enable seamless
integration between HPC and quantum computing through interoperable,
vendor-neutral technologies. By bringing together leaders from industry,
academia, and research, openQSE seeks to establish a community-driven
foundation for the next generation of quantum–HPC software.

#### 2.1 Repository Description and Activity

At the time of this application there are several public and private
repositories in the openQSE github organization. These are subject to
modification, addition or deletion.

##### 2.1.1 openqse-spec

**Private Repository**

The `openqse-spec` repository contains the evolving openQSE specification.
It serves as the primary location for architectural concepts, technical
proposals, and design discussions.

The repository currently hosts active discussions and draft proposals. The
expected maturation path is:

1. Concept development and discussion within the community
2. Formalization into white papers or peer-reviewed publications
3. Consolidation into stable specification documents
4. Transition of accepted material into versioned specification commits

This repository represents the long-term technical foundation of openQSE.

##### 2.1.2 openqse-admin

**Public Repository**

The `openqse-admin` repository maintains administrative records for the
project, including minutes from the weekly openQSE meetings.

It provides transparency into ongoing discussions, decisions, and project
direction.

##### 2.1.3 openqse.github.io

**Public Repository**

This repository hosts the public website for openQSE: **openqse.org**

It contains project information and community-facing material.

##### 2.1.4 Workshops

**Public Repository**

The `Workshops` repository contains presentations delivered during the
weekly openQSE meetings.

It serves multiple purposes:

* Documentation of ongoing technical efforts
* A historical record of progress
* A knowledge-sharing platform

This repository provides visibility into active work across the ecosystem.

##### 2.1.5 DEFw (Distributed Execution Framework)

**Public Repository**

DEFw is a Distributed Execution Framework that forms the foundation of the
ORNL Quantum Framework. It enables integration of HPC and quantum
computing resources through a structured communication model.

DEFw provides:

* A protocol-based communication layer between distributed processes
* Resource abstraction across heterogeneous systems
* Support for coordinated execution across HPC and QC environments
* Extensible interfaces for higher-level orchestration frameworks

It establishes the execution substrate upon which hybrid HPC–QC workflows
can be built.

##### 2.1.6 QFw (Quantum Framework Prototype)

**Private Repository**

QFw is a prototype Quantum Framework built on top of DEFw. It demonstrates
practical integration of quantum resources into HPC environments.

Key capabilities include:

* Support for hybrid application with minimum changes,
* Conversion of circuits (e.g., via Qiskit/Pennylane) into standardized
  representations such as QASM
* Coordinated dispatch of quantum workloads through HPC scheduling environments

QFw represents the experimental platform validating openQSE architectural
concepts in real hybrid deployments.

##### 2.1.7 chemistry_example_aim2

**Private Repository**

This repository contains a representative hybrid quantum chemistry
application.

It demonstrates integration between:

* Classical electronic structure tools (e.g., GAMESS)
* Quantum algorithms implemented via Qiskit
* Hybrid workflows such as VQE

The repository provides a concrete example of:

* Data exchange between classical chemistry codes and quantum circuit generation
* Distributed execution of parameterized quantum circuits
* HPC–QC co-scheduling and workflow orchestration

It serves as a validation use case for the broader openQSE ecosystem.

##### 2.1.8 qScheduler

**Public Repository**

The `qScheduler` repository defines the requirements and architectural
concepts for a second-level quantum-aware scheduler.

This scheduler operates below the traditional HPC resource manager and is
intended to:

* Manage quantum resource allocation
* Coordinate access to quantum processing units (QPUs)
* Handle queueing, arbitration, and policy enforcement
* Support hybrid HPC–QC workflows

The repository focuses on defining requirements, interfaces, and
interaction models rather than providing a production implementation.

##### 2.1.9 qSchedSim

**Private Repository**

`qSchedSim` is a scheduler simulation environment designed to evaluate
candidate algorithms for a second-level quantum scheduler.

It enables:

* Modeling of quantum resource contention
* Evaluation of scheduling policies
* Analysis of throughput, latency, and fairness

This simulation platform informs the design decisions captured in
`qScheduler`.

##### 2.1.10 HAL

**Private Repository**

HAL is a collaboration space between openQSE, ORNL, MQSC, and IBM.

Its purpose is to align:

* QRMI (Quantum Resource Management Interface)
* QDMI (Quantum Device Management Interface)

The repository supports joint technical discussions, interface
harmonization, and prototype efforts aimed at establishing interoperable
standards for quantum resource and device management.

##### 2.1.11 Steering-committee

**Private Repository**

This repository contains the meeting minutes and documentation of the
openQSE Steering Committee.

It records governance discussions, strategic decisions, and long-term
planning activities.

### 3. Statement on Alignment with High Performance Software Foundation's Mission

openQSE aligns strongly with the mission of the High Performance Software
Foundation by advancing open, community-driven software that enables
scalable, interoperable, and production-oriented high-performance
computing workflows.

At its core, openQSE is focused on producing **open specifications** and
**reference implementations** for integrating and managing quantum
computing resources within existing HPC environments. The project
addresses a critical gap in the HPC ecosystem: enabling quantum
resources—ranging from simulators to near-term and future fault-tolerant
quantum systems—to be treated as first-class components of HPC workflows,
schedulers, and runtime systems.

openQSE is explicitly designed for **deployment in real HPC
environments**, including national laboratories, universities, and other
large-scale data centers. It builds on established HPC practices and
software stacks, emphasizing portability, reproducibility, and operational
realism rather than standalone or cloud-only quantum workflows. This
directly supports HPSF’s goal of fostering production-quality software
that can be adopted and sustained by the HPC community.

The project is **community-driven by design**, with active participation
from national laboratories, universities, HPC centers, vendors, and
industry partners worldwide. Both users and developers contribute to
shaping the specifications, implementations, and governance, ensuring that
the software evolves in response to real operational needs rather than
single-vendor requirements.

Finally, openQSE **simplifies the deployment of quantum-enabled
applications across multiple modalities**, including local, on-premise,
and cloud-based quantum resources, while maintaining a consistent
HPC-centric execution and management model. This emphasis on
interoperability, openness, and long-term sustainability closely matches
HPSF’s mission to support collaborative development of high-performance
software ecosystems.


### 4. Project Website (please provide a link)

- [openqse.org](https://www.openqse.org)
- [github wiki](https://github.com/openQSE/openqse-admin/wiki)

### 5. Open Source License (please provide a link)

The openQSE repository hosts both the project specification and its
reference implementation, with licenses chosen to support broad adoption
and long-term sustainability.

* **Specification:** Licensed under **Creative Commons Attribution 4.0
  International (CC BY 4.0)**
  [https://creativecommons.org/licenses/by/4.0/](https://creativecommons.org/licenses/by/4.0/)

* **Reference Implementation:** Licensed under the **BSD 3-Clause
  License**, enabling permissive use and integration across academic,
  government, and commercial HPC environments
  [https://opensource.org/license/bsd-3-clause/](https://opensource.org/license/bsd-3-clause/)

### 6. Code of Conduct (please provide a link)

[Code of Conduct](https://github.com/openQSE/openqse-spec/blob/main/governance/CODE_OF_CONDUCT.md)


### 7. Governance Practices (please provide a link)

[Project Governance](https://github.com/openQSE/openqse-spec/blob/main/governance/GOVERNANCE.md)

### 8. Two Sponsors from the High Performance Software Foundation's Technical Advisory Committee

- TODO: Talk to Damien (ORNL) to get the sponsors


### 9. What is the project's solution for source control?

- github

### 10. What is the project's solution for issue tracking?

- github

### 11. Please list all external dependencies and their license

- No external dependencies at this point

### 12. Please describe your release methodology and mechanics

openQSE plans to follow a **predictable annual release cycle**, with one
major release per year. Each major release will bundle a stable version of
the openQSE specification together with corresponding updates to the
reference implementation, ensuring alignment between the standard and its
implementation.

In addition to the annual major release, **minor or patch releases may be
issued on an as-needed basis** to address critical bugs, clarifications to
the specification, or operational issues identified by the community. The
Technical Steering Committee (TSC) will review release readiness and
approve releases as part of its regular governance process.

This release methodology is designed to balance **stability and
reproducibility**, which are essential for deployment in HPC environments,
with the flexibility needed as the project evolves and adoption grows
across laboratories, universities, and industry.

### 13. Please describe Software Quality efforts (CI, security, auditing)

openQSE uses **GitHub** as its primary development platform and will
leverage **GitHub Actions** for continuous integration (CI). CI workflows
will be used to automatically build and test changes to the reference
implementation, ensuring that contributions meet baseline quality and
compatibility requirements before being merged.

All code changes are reviewed through **GitHub pull requests**, providing
transparency and traceability for design decisions and technical changes.
Security-related issues will be tracked using GitHub’s issue and advisory
mechanisms as appropriate. As the project matures, additional testing,
security scanning, and auditing practices will be introduced based on
community needs and deployment experience.

### 14. Please list the project's leadership team

- Amir Shehata (@amirshehataornl), ORNL
- Travis Humble (@travishumble), ORNL
- Mitsuhisa Sato (@), RIKAN
- Miwako Tsuji (@miwakotsuji), RIKAN
- Ermal Rrapaj (@ermalrrapaj), LBL
- Katherine Klymko (@kklymko), LBL
- Laura Schulz (@), ANL
- Martin Schulz (@schulzm), TUM

### 15. Please list the project members with access to commit to the mainline of the project

- Antonio Corcoles
- Aleksander Wennersteen
- Alex Chernoguzov
- Andrea Delgaod
- Catalina Albornoz
- Christian Heiter
- Claire Marvinney
- Coleman Collins (@ColemanCollins)
- Daniel Chaves Claudino
- Emre Sahin
- Eric Mansfield
- Esteban Ginez
- Grace Johnson
- Guen Prawiroatmodjo (@guenp)
- Hiroshi Horii
- Jiri Schindler (@jiri-ionq)
- Jorge Echavarria
- Josh Moles (@jmoles)
- Justin Lietz
- Katherine Klymko
- Kevin Kissell
- Lee O'Riordan
- Lukas Burgholzer
- Laura Schulz
- Martin Schulz
- Mikael Johansson
- Miwako Tsuji
- Neal Erickson
- Patrick Deuley (@mocha)
- Peter Groszkowski
- Ryan Hoffman
- Ryan Landfield
- Sebastian Stern
- Smriti Bajaj
- Spencer Churchill (@splch)
- Thomas Naughton III
- Tom Beck
- Tyler Takety
- Travis Humble
- Yiannis Papadopoulos
- Xin Zhan
- Yasuko Eckert

### 16. Please describe the project's decision-making process

openQSE follows a **two-level, consensus-driven decision-making process**
that separates project governance from day-to-day technical execution.

At the **governance level**, the Steering Committee (SC)
provides overall direction and oversight for the project. The SC is
responsible for maintaining the project’s governance model, approving and
managing the acceptance of new members, ensuring alignment with the
project’s mission, and supporting community growth and external
engagement. The project aims to reach consensus within the SC whenever
possible; when consensus cannot be reached, decisions are made through a
formal SC vote.

At the **technical execution level**, day-to-day project activities are
coordinated by a **general chair** (currently Amir Shehata), who oversees
openQSE architecture, progress, coordinates contributors, and ensures
alignment between the specification and the reference implementation.
Technical contributions are reviewed through GitHub pull requests.
Maintainers, domain experts who have signed up to review specific parts of
the codebase, provide technical reviews and guidance. Pull requests are
approved and merged by members with merge privileges, informed by
maintainer reviews.

This structure allows openQSE to balance transparent governance and
community participation with efficient technical decision-making and
operational execution.

### 17. What is the maturity level of your project?

- Emerging

### 18. Please list the project's official communication channels

- email list
- slack
- teams meetings


### 19. Please list the project's social media accounts

- linkedin

### 20. Please describe any existing financial sponsorships

Contributors to openQSE are primarily supported by their **home
institutions**, including national laboratories (e.g., OLCF/NERSC funding)
and universities, which provide salary support for time spent on the
project. Some contributors also contribute voluntarily outside of their
institutional commitments.

Current funding for openQSE includes **institutional support and
government programs**, such as LDRD or other lab-level discretionary
funding that enables developers to advance the project. Additional funding
may come from collaborations with vendors or international partners,
though these are negotiated on a case-by-case basis.

openQSE also benefits from **in-kind support**, including access to HPC
resources for development and testing. For example, contributors may
receive compute cycles on national lab supercomputers such as Frontier or
Perlmutter, as well as access to cloud-based resources, to enable
continuous integration, testing, and validation of the reference
implementation.

As the project matures, openQSE plans to pursue broader sponsorship
opportunities, including vendor collaborations, and international research
partnerships, to sustain both development and operational activities.


### 21. Please describe the project's infrastructure needs or requests

openQSE is seeking HPSF support to organize an **annual user and developer
meeting co-located with the HPSF conference**.

In addition, openQSE seeks HPSF support for:

* A **paid GitHub organization plan**, to support enterprise-grade
  repository management, access control, security features, and long-term
  project sustainability.
* Support for maintaining and scaling our **continuous integration (CI)
  infrastructure**, ensuring code quality, automated testing, and
  interoperability across the ecosystem.


# Workflow

A (quantum) workflow is a set of processing steps to be executed on a set of compute resources to produce a result. [quantum](quantum_resource.md) and [classical resources](classical_resource.md) to produce a result.

_Note: a workflow that does not involve a quantum resource is certainly possible--but also out of scope for OpenQSE's purposes._

---

## Examples

Workflows can be defined in a variety of ways and can take many forms--they can be as loosely represented as an imperative script (e.g., Python script or Jupyter notebook), or as strictly defined as a distributed flow in a directed graph representation (e.g., Airflow or Prefect).

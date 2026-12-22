# Workload Target Requirements Supplemental Material

The following content supplements the [Workload Target Requirements](https://docs.margo.org/specification/workload-targets/workload-target-requirements) documentation in the core specification with requirements clarifications specific to workload targets supporting the Compose deployment technology.

Workloads supporting the Compose deployment technology MUST provide the following additional components:

- Ability to deploy Compose files
- An OCI container runtime, for example, Docker or Podman

## Device-sourced application parameters

A Workload Target supporting device-sourced application parameters MUST make the selected target's local install context available to its WFM Client as specified in the core [Workload Target Requirements](https://docs.margo.org/specification/workload-targets/workload-target-requirements#device-sourced-application-parameters). Before starting or updating a Compose component, the client MUST resolve and validate its applicable device-sourced parameters according to the core specification. It MUST NOT log their resolved values.

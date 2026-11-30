# AKS Flex Node GPU Sample

Small sample for attaching an Azure GPU VM to AKS clusters with AKS Flex Node, installing the NVIDIA GPU Operator, and running a GPU smoke pod.

## Project Scope

- Attach an external GPU VM to AKS and move it between clusters A and B.
- Validate T4 workloads with NVIDIA GPU Operator and A10 vGPU workloads with NVIDIA DRA.
- Provide scripts for preflight checks, provisioning, joining, GPU validation, host reset, and opt-in cleanup.

## Networking Paths And Documentation

See [Azure CNI vs. no-CNI](AKS_CNI_COMPARISON.md) for the networking
responsibilities, ARM registration differences, and official/source evidence.

The [test runbook](FLEXNODE_CLUSTER_PORTABILITY.md) has three parts:

| Path | Scope and status | Details |
| --- | --- | --- |
| Azure CNI | Historical bootstrap-token workflow; GPU execution and cluster movement tested. Current-preview ARM FlexNodes pool creation remains blocked by service-side network validation. | [Azure CNI runbook](FLEXNODE_CLUSTER_PORTABILITY.md#part-1-azure-cni) |
| no-CNI (`--network-plugin none`) | C's CPU operator workflow passed: Unbounded, ARM pool/Machine, managed identity, and bidirectional networking. Includes setup and repeat-test commands. | [C test](FLEXNODE_CLUSTER_PORTABILITY.md#part-2-no-cni-network-plugin-none) |
| Troubleshooting and precautions | Registration, routing, bootstrap, GPU repairs, secret handling, safe cleanup, and billing boundaries. | [Troubleshooting](FLEXNODE_CLUSTER_PORTABILITY.md#part-3-troubleshooting-and-precautions) |

**A10 CUDA / GRID recovery:** If `nvidia-smi` works on the VM but fails in
`kube1`, or DRA cannot find `libnvidia-ml.so.1`, see the
[manual A10 recovery and validation steps](FLEXNODE_CLUSTER_PORTABILITY.md#a10-cuda--grid-driver-recovery).
This recovery is documented separately from the existing scripts.

**The current scripts implement the historical Azure CNI lab, not the current
public-preview workflow. Do not rerun them unchanged to validate the preview.**
Preview features are for evaluation, not production, and are excluded from AKS
service-level agreements.

Cluster C and its CPU VM are retained for further evaluation and incur compute,
disk, and networking charges; Free tier applies only to the control plane.
For retained C, use the [repeat-test steps](FLEXNODE_CLUSTER_PORTABILITY.md#step-by-step-reproduction-for-cluster-c),
not the new-environment provisioning/bootstrap commands.

## Files

- [env.example](env.example) - sample settings for Azure, AKS, and the GPU host.
- [preflight.sh](preflight.sh) - checks tools, cluster access, GPU quota, and image availability.
- [provision.sh](provision.sh) - creates cluster B and the GPU VM when needed.
- [flexnode.sh](flexnode.sh) - joins, configures GPU support, validates, or resets the host.
- [gpu-smoke-pod.yaml](gpu-smoke-pod.yaml) - GPU smoke workload.
- [flexnode-c-network-smoke.yaml](flexnode-c-network-smoke.yaml) - restricted, node-pinned CPU HTTP Pods/Services for the C networking test.
- [cleanup.sh](cleanup.sh) - opt-in resource group cleanup; preserves cluster A.

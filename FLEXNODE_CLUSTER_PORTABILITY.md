# AKS Flex Node Test Runbook

This document separates the two tested networking paths from troubleshooting.
All recorded observations are dated **2026-11-30**, unless marked historical.
They are not guarantees about later preview releases.

For the official guidance, source evidence, and decision table, see
[Azure CNI vs. no-CNI](AKS_CNI_COMPARISON.md).

1. [Part 1: Azure CNI](#part-1-azure-cni) - existing A/B clusters, GPU tests,
   host movement, and the observed ARM pool blocker.
2. [Part 2: no-CNI](#part-2-no-cni-network-plugin-none) - isolated C cluster,
   managed-identity registration, and reproducible CPU networking tests.
3. [Part 3: Troubleshooting and precautions](#part-3-troubleshooting-and-precautions) -
   symptoms, diagnostic checks, safe recovery, secrets, and cleanup.

**A10 CUDA failing after join or reset?** Go directly to
[A10 CUDA / GRID driver recovery](#a10-cuda--grid-driver-recovery).

**Scope:** the repository scripts implement the historical Azure CNI lab.
The current-preview C test uses the upstream operator guide instead.
Do not change A/B's networking or reuse their token configs to reproduce C.

## Part 1: Azure CNI

### Environment and result

| Item | Cluster A | Cluster B |
| --- | --- | --- |
| Cluster / resource group | `aks-storage-test` / `aks-test-rg` | `aksflex-gpu-test-b` / `aksflex-gpu-test-eastus2-rg` |
| Region | `westus3` | `eastus2` |
| Control-plane version | `1.34.8`; managed workers inspected at `1.33.10` | `1.34.8` |
| Networking | Azure CNI | Azure CNI |
| Service CIDR / DNS | `172.17.0.0/16` / `172.17.0.10` | `10.200.0.0/16` / `10.200.0.10` |
| Recorded GPU result | T4 historical test passed; A10 B-to-A move passed | T4 historical test and recreated A10 DRA test passed |
| Current-preview ARM result | A10 agent logged `AuthorizationFailed`; no FlexNodes pool created by the move | FlexNodes pool creation rejected by service-side network validation |

The A10 VM is `aksflex-a10-gpu-rg/aksflexgpu-a10-01`, `westus2`,
`Standard_NV36ads_A10_v5`, Spot with eviction policy `Deallocate`.
It has private IP `10.0.0.4`, host Ubuntu 22.04, kernel `6.8.0-1073-azure`,
GRID `580.178.04`, and reports `NVIDIA A10-24Q` with 24512 MiB.
The verified historical agent is `v0.1.2`; the worker reported Ubuntu 24.04.4,
kubelet `1.34.8`, and containerd `2.0.4`.

The older T4 host `aksflexgpu01` and GRID `570.211.01` results are historical.
Do not use those hostnames, image assumptions, or driver versions as current
A10 provisioning instructions.

### Historical Azure CNI workflow

Use this section only for the existing script-based lab, not C or current
ARM registration. Verify `.env` selects the intended VM before any host action.

```bash
# On first setup only; do not overwrite an existing configured .env.
cp env.example .env
# Configure subscription, cluster names, VM and TARGET_HOST in .env.
./preflight.sh
./provision.sh

./flexnode.sh join a
./flexnode.sh gpu-stack a
./flexnode.sh validate a
```

Replace `a` with `b` for B. `join` generates a fresh bootstrap-token config,
starts the worker, handles the current daemon CSR, and installs a separate
FlexNode kube-proxy in `aks-flex-system`. It is not the C managed-identity
bootstrap workflow.

For an already installed, checksum-verified agent, set
`FLEXNODE_SKIP_AGENT_INSTALL=true` in the local environment before `join`.
The default is `false`; the flag neither installs nor verifies an agent.
The recreated A10 archive SHA256 was:

```text
09da8ed4a3cc4962d36c8168d82b8af492e7fac59eb1b787ce70aab25f800be3
```

#### Moving an existing host between A and B

Movement is disruptive. Confirm source/target contexts and VM ownership first.
For A10, use `aksflexgpu-a10-01`, not the historical T4 name.

```bash
SOURCE_CONTEXT=aksflex-gpu-test-b
TARGET_ALIAS=a
NODE_NAME=aksflexgpu-a10-01

kubectl --context "$SOURCE_CONTEXT" get node "$NODE_NAME" -o wide
kubectl --context "$SOURCE_CONTEXT" cordon "$NODE_NAME"
kubectl --context "$SOURCE_CONTEXT" drain "$NODE_NAME" \
  --ignore-daemonsets --delete-emptydir-data --timeout=10m
./flexnode.sh reset
# Verify on the selected host: agent stopped and kube1 no longer active.
kubectl --context "$SOURCE_CONTEXT" delete node "$NODE_NAME"
./flexnode.sh join "$TARGET_ALIAS"
```

After joining, use the appropriate GPU path below and verify the intended
node's Ready status, GPU inventory, and a fresh node-pinned workload.
Do not let two operators move the same physical host concurrently.
Local reset and Kubernetes Node deletion are separate operations.

#### GPU validation: choose the allocation path

| Path | Preparation | Workload contract |
| --- | --- | --- |
| Historical T4 / device plugin | `./flexnode.sh gpu-stack <a|b>` | `nvidia.com/gpu` and `gpu-smoke-pod.yaml` |
| A10 / NVIDIA DRA | Supported host GRID driver, worker driver visibility, DRA `25.8.1` | `ResourceClaimTemplate` and `resources.claims` |

For DRA, first confirm the target serves the APIs and has a healthy managed
node for the controller. Select the intended Azure CNI context explicitly;
the example uses A, where A10 was last verified:

```bash
set -euo pipefail
GPU_CONTEXT=aks-storage-test
kubectl --context "$GPU_CONTEXT" get node aksflexgpu-a10-01 -o wide
kubectl --context "$GPU_CONTEXT" get nodes -o wide
kubectl --context "$GPU_CONTEXT" api-resources |
  grep -E 'deviceclasses|resourceslices|resourceclaims'
helm repo add nvidia https://helm.ngc.nvidia.com/nvidia
helm repo update
helm upgrade --install nvidia-dra-driver-gpu nvidia/nvidia-dra-driver-gpu \
  --kube-context "$GPU_CONTEXT" \
  --version 25.8.1 --create-namespace --namespace nvidia-dra-driver-gpu \
  --set resources.gpus.enabled=true --set gpuResourcesEnabledOverride=true \
  --set controller.nodeSelector=null \
  --set "controller.tolerations[0].key=CriticalAddonsOnly" \
  --set "controller.tolerations[0].operator=Exists" \
  --set controller.affinity=null \
  --set featureGates.IMEXDaemonsWithDNSNames=false \
  --set nvidiaDriverRoot=/
kubectl --context "$GPU_CONTEXT" label node aksflexgpu-a10-01 \
  nvidia.com/gpu.present=true --overwrite
kubectl --context "$GPU_CONTEXT" -n nvidia-dra-driver-gpu get pods -o wide
kubectl --context "$GPU_CONTEXT" get deviceclasses
kubectl --context "$GPU_CONTEXT" get resourceslices -o wide
```

The historical A10 repair copied `nvidia-smi` into `kube1` and exposed the
installed host CUDA/NVML libraries through relative links. See
[A10 CUDA / GRID driver recovery](#a10-cuda--grid-driver-recovery) for the
manual repair details and post-repair checks.
Require the DRA controller `1/1`, the intended node's plugin `2/2`, and fresh
`gpu.nvidia.com` / `compute-domain.nvidia.com` ResourceSlices.

Run a DRA workload pinned to A10:

```bash
kubectl --context "$GPU_CONTEXT" apply -f - <<'YAML'
apiVersion: resource.k8s.io/v1
kind: ResourceClaimTemplate
metadata:
  name: gpu-dra-smoke
spec:
  spec:
    devices:
      requests:
        - name: gpu
          exactly:
            deviceClassName: gpu.nvidia.com
            count: 1
---
apiVersion: v1
kind: Pod
metadata:
  name: gpu-dra-smoke
spec:
  restartPolicy: Never
  nodeSelector:
    kubernetes.io/hostname: aksflexgpu-a10-01
  resourceClaims:
    - name: gpu
      resourceClaimTemplateName: gpu-dra-smoke
  containers:
    - name: cuda-vectoradd
      image: nvcr.io/nvidia/k8s/cuda-sample:vectoradd-cuda12.5.0-ubuntu22.04
      resources:
        claims:
          - name: gpu
YAML
kubectl --context "$GPU_CONTEXT" wait --for=condition=PodScheduled \
  pod/gpu-dra-smoke --timeout=5m
kubectl --context "$GPU_CONTEXT" wait --for=jsonpath='{.status.phase}'=Succeeded \
  pod/gpu-dra-smoke --timeout=10m
kubectl --context "$GPU_CONTEXT" get pod gpu-dra-smoke -o wide
kubectl --context "$GPU_CONTEXT" logs gpu-dra-smoke
kubectl --context "$GPU_CONTEXT" delete pod gpu-dra-smoke
kubectl --context "$GPU_CONTEXT" delete resourceclaimtemplate gpu-dra-smoke
```

Acceptance: the Pod runs on A10, exits `0`, and its logs contain `Test PASSED`.
Never allocate the same GPU concurrently through DRA and the device plugin.

### 2026-11-30 A10 Recreation And Successful Rerun

The initial portal Node existed but was stale: UID
`31f7526a-d1b8-4442-bf63-00bcea3b635f`, Ready `Unknown`,
last heartbeat `2026-06-23T16:02:15Z`. Exact VM/resource-group and accessible
Resource Graph lookups found no matching VM. This was not evidence of quota
exhaustion.

After authorization, the missing A10 VM was recreated in `westus2`, using an
available SKU and verified quota. Its 256 GiB Premium SSD disk and bidirectional
peering to B's `10.224.0.0/12` VNet were verified. The supported GRID
`580.178.04` and checksum-verified agent `v0.1.2` were installed.
Only the stale A10 Node/ResourceSlices were removed.
The clean Canonical Ubuntu host used Trusted Launch with Secure Boot/vTPM
disabled for the GRID installation prerequisites. These are recorded test
settings, not a recommendation to weaken another VM's security policy.

| Verification | Recorded result on B |
| --- | --- |
| Fresh Node | UID `d84c2819-b9a1-41c6-a3e4-bfc2cf7d77a8`, Ready, kubelet `1.34.8` |
| Host / worker | Agent active, config `0600 root:root`; missing worker `nvidia-smi` and library links repaired |
| DRA | Existing `25.8.1` reused; controller `1/1`, A10 plugin `2/2`; fresh ResourceSlices at `02:12:23Z` |
| CUDA | Node-pinned `a10-vectoradd` in `aks-flexnode-rerun`: Succeeded, exit `0`, `Test PASSED` |
| DNS / logs | Kubernetes Service resolved through `10.200.0.10` to `10.200.0.1`; API-server logs worked |
| Cleanup | Test Pods, claim template, namespace, temporary credentials and installers removed; A10 retained |

This passed Kubernetes/GPU/networking through the historical token path.
The agent still logged best-effort ARM registration authorization failure:
it was **not** a successful current-preview ARM registration test.

### 2026-11-30 Upgraded CLI And ARM Pool Retest

Azure CLI was upgraded from system `2.87.0` to user-local `2.93.0` using the
official Microsoft Debian package with its APT-metadata SHA256 verified.
`~/.local/bin/az` launches `~/.local/opt/azure-cli-2.93.0`; `/usr/bin/az`
was not replaced. Extension `aks-preview` was verified as `22.0.0b8`.
Both preview features and the ContainerService provider were Registered.

The retry targeted only B's logical pool, after its latest operation succeeded:

```bash
az aks nodepool add --subscription "<target-subscription>" \
  -g aksflex-gpu-test-eastus2-rg --cluster-name aksflex-gpu-test-b \
  --name aksflexnodes --vm-set-type FlexNodes --mode User \
  --kubernetes-version 1.34.8 --max-pods 250 --max-unavailable 1 -o none
```

| Request | UTC | Result | Correlation ID | Request ID |
| --- | --- | --- | --- | --- |
| CLI PUT, `2026-06-02-preview` | `02:33:29Z`-`02:33:42Z` | Exit `1`, `InvalidParameter` | `b27f58a7-d1f9-4db2-8c37-7b05ab23233d` | `f6c18cc8-c751-4184-8929-be1baf61f473` |
| Direct PUT, `2026-05-02-preview` | `02:34:03Z`-`02:34:06Z` | HTTP `400`, `InvalidParameter` | `c5d76697-cd9b-4d63-aa5d-e38306dadd97` | `ba53e2c0-5b53-4cef-8960-6d0fa396aa24` |

The direct request used the same pool path and properties:

```json
{
  "properties": {
    "type": "FlexNodes",
    "mode": "User",
    "orchestratorVersion": "1.34.8",
    "maxPods": 250,
    "upgradeSettings": { "maxUnavailable": "1" }
  }
}
```

Both returned:

```text
Code: InvalidParameter
Message: Flex node pools require networkProfile.networkPlugin to be 'none'.
Target: networkProfile.networkPlugin
```

B retained Azure CNI and its existing VMSS system pool. At this retry's
inspection, A10 remained Ready on B with the same fresh UID and healthy DRA.
The retry did not run CUDA again or reset the host; raw debug captures were
removed after extracting request metadata.

Microsoft Learn explicitly permits attachment to existing Azure CNI and
Azure CNI powered by Cilium clusters, while noting that AKS-managed CNI does
not extend to external Flex nodes. This observed **pool API rejection remains
an unresolved service/documentation discrepancy**, not a universal rule that
every VM attachment requires a new no-CNI cluster. Use the metadata above for
Azure Support; do not convert B's CNI to work around it.

### 2026-11-30 A10 Move From B To A

The separate, subsequent move cordoned/drained B, reset the exact A10 host,
deleted B's Node, and ran `./flexnode.sh join a`. GRID `580.178.04` and the
existing agent were retained. Peerings `A10ToClusterA` and `ClusterAToA10`
connected `10.0.0.0/16` and `10.10.0.0/16`, both Connected, with the return
peering FullyInSync.

| Verification | Recorded result on A |
| --- | --- |
| Node | UID `7a1aac72-2c1b-4a74-896c-6ab5913b470a`, Ready, kubelet `1.34.8`, IP `10.0.0.4` |
| Agent / config | Active; config `0600 root:root` |
| DRA | `25.8.1`, controller `1/1`, A10 plugin `2/2`, both ResourceSlice drivers published |
| GPU Operator | Existing installation reused; targeted validator recovery completed without a Helm upgrade |
| CUDA | A10-pinned DRA VectorAdd: Succeeded, exit `0`, `Test PASSED`; smoke resources removed |
| ARM | Agent still logged `AuthorizationFailed`; no ARM pool created by this move |

At the C test's final cross-check, A10 was on **A**, not B, and remained healthy.
The C test did not move, reset, or upgrade A10.

## Part 2: no-CNI (network plugin none)

`networkPlugin=none` means **no AKS-managed CNI**, not Kubernetes without
working pod networking. C uses customer-installed **Unbounded-Net**, not
Calico. The VM is created separately; an ARM FlexNodes pool is a logical group
and does not provision its compute. Bootstrap creates the child ARM Machine
and joins its Kubernetes Node.

### 2026-11-30 Getting-Started Guide Test On Cluster C

**PASS: the Ubuntu CPU-host operator workflow, including actual ARM Machine
registration and bidirectional workload networking.** GPU on C, Calico,
upgrade/reset/deletion lifecycle, and production behavior were not tested.

Source: [operator guide at commit
`0573e4324bbf57e3e57dba97c72d2fcb08ce631b`](https://github.com/Azure/AKSFlexNode/blob/0573e4324bbf57e3e57dba97c72d2fcb08ce631b/docs/usage/getting-started.md).

#### Tested configuration

| Item | Recorded value |
| --- | --- |
| CLI / extension | Azure CLI `2.93.0` / `aks-preview` `22.0.0b8` |
| Releases | AKS `1.36.2`, Unbounded `v0.8.0`, agent `v0.2.0` |
| Resource group / region | `aksflex-arm-test-rg` / `eastus2` |
| Cluster | `aksflex-arm-test-c`, Free tier, `networkPlugin=none` |
| System pool | `systempool`, one `Standard_D2as_v6`, 32 GiB Premium_LRS OS disk |
| Flex pool | `aksflexnodes`, User/FlexNodes, `1.36.2`, maxPods `250`, maxUnavailable `1` |
| CPU VM | `aksflex-cpu-c-01`, `Standard_D4as_v6`, Ubuntu 24.04.5, kernel `7.0.0-1020-azure`, 32 GiB StandardSSD_LRS disk, system-managed identity |
| VNet / node subnets | `10.81.0.0/16`; managed `10.81.1.0/24`; Flex `10.81.2.0/24` |
| Pod CIDRs | Managed `10.83.0.0/16`; Flex `10.85.0.0/16` |
| Services / DNS | `10.84.0.0/16` / `10.84.0.10` |

The guide permits one routed VNet, so no additional VNet peering was needed.
The two-vCPU system node was a minimal-test substitution; the Flex host still
meets the guide's four-vCPU prerequisite. `D4s_v6` was unavailable in this
subscription/region; `D4as_v6` was available within quota.

#### Timeline and acceptance evidence

| Event | UTC on 2026-11-30 | UTC+08:00 |
| --- | --- | --- |
| Start cluster creation | 02:51:07 | 10:51:07 |
| Start host bootstrap | 03:04:38 | 11:04:38 |
| Bootstrap exit `0`, ensure-machine `status=ok` | 03:04:51 | 11:04:51 |
| Networking acceptance complete | 03:10:55 | 11:10:55 |
| Smoke cleanup / retained-resource check complete | 03:18:01 | 11:18:01 |

| Check | Observed result |
| --- | --- |
| ARM pool | Succeeded, FlexNodes, version `1.36.2` |
| ARM Machine | `aksflex-cpu-c-01`, Succeeded; nodeName matches; desired/current version `1.36.2`; maxPods `250`, verified through CLI list and direct GET |
| Managed Node | `aks-systempool-13830136-vmss000000`, Ready, `10.81.1.4`, Site `cluster` |
| Flex Node | Ready, `10.81.2.4`, Site `flex-site`, UID `92de34f7-9415-42f8-94b7-74d3e7815ce8` |
| Flex worker | Ubuntu 24.04.4, inherited host kernel, containerd `2.1.8`; kubelet `1.36.2` |
| Host state | Agent active/enabled; `kube1` kubelet/containerd active; config/marker `600 root:root`; 27 GiB available under `/var/lib` |
| SitePeering / components | Two sites, two nodes, mesh mode; all nine Unbounded-system Pods Ready |
| RBAC | Daemon ClusterRole/Binding appeared after pool creation; watch authorization `yes`; no manual RBAC patch |

Two restricted HTTP Pods were explicitly scheduled to the managed/Flex nodes.
The fixture is [flexnode-c-network-smoke.yaml](flexnode-c-network-smoke.yaml).

| Source | Target | Exact observed body |
| --- | --- | --- |
| Managed Pod `10.83.0.12` | Flex Pod `10.85.0.3:8080` | `flex-ok` |
| Managed Pod | Flex ClusterIP `10.84.90.143:8080` | `flex-ok` |
| Managed Pod | `flex-http.flexnode-guide-smoke.svc.cluster.local:8080` | `flex-ok` |
| Flex Pod `10.85.0.3` | Managed Pod `10.83.0.12:8080` | `managed-ok` |
| Flex Pod | Managed ClusterIP `10.84.87.85:8080` | `managed-ok` |
| Flex Pod | `managed-http.flexnode-guide-smoke.svc.cluster.local:8080` | `managed-ok` |

From both Pods, DNS resolved the Kubernetes Service to `10.84.0.1` and both
HTTP Services to their expected ClusterIPs. Real `kubectl exec` executed the
probes; API-server logs returned `managed server ready` and `flex server ready`.

Smoke Pods/Services/namespace, temporary credentials and installers were removed.
C, its CPU VM, pool, runtime config and completion marker were retained.
The final shared default context was C and was not reset to A/B.
The successful C result does not remove B's Azure CNI ARM pool blocker.

### Step-by-step reproduction for cluster C

These are reproducible commands for the tested configuration, not a verbatim
shell transcript. **Workstation:** steps 0-5 and 7-9, in one Bash shell.
**CPU VM as root:** step 6 only. Never run host bootstrap on A10.

- **Retained C:** step 0 for tools/variables, then steps 7-9. Do not reprovision
  or bootstrap the existing host.
- **New environment:** choose new RG/cluster names, verify quota/SKU availability,
  CIDRs and SSH source IP, then follow all steps. Creation is billable.

#### 0. Prepare the workstation

The pinned checksums are for Linux amd64. Confirm the subscription and versions:

```bash
set -euo pipefail
SUBSCRIPTION_ID=$(az account show --query id -o tsv)
export SUBSCRIPTION_ID
az account show --query '{name:name,state:state}' -o table
az version --query '"azure-cli"' -o tsv
az extension show --name aks-preview --query version -o tsv

export RG_C=aksflex-arm-test-rg LOCATION_C=eastus2
export CLUSTER_C=aksflex-arm-test-c VNET_C=aksflex-arm-test-vnet
export CONTROL_IDENTITY_C=aksflex-arm-test-control
export FLEX_POOL_C=aksflexnodes VM_C=aksflex-cpu-c-01
export AKS_VERSION_C=1.36.2 UNBOUNDED_VERSION_C=v0.8.0
export FLEX_AGENT_ROLE=8f139b0f-7eaf-460b-a9da-5b1246d9ed0d

PREVIOUS_KUBECONFIG_C="${KUBECONFIG-}"
PREVIOUS_PATH_C="$PATH"
WORK_C=$(mktemp -d)
export WORK_C KUBECONFIG="$WORK_C/kubeconfig-c" PATH="$WORK_C:$PATH"
curl -4 --fail --location --retry 3 --connect-timeout 20 --max-time 300 \
  -o "$WORK_C/unbounded.tar.gz" \
  "https://github.com/Azure/unbounded/releases/download/$UNBOUNDED_VERSION_C/kubectl-unbounded-linux-amd64.tar.gz"
printf '%s  %s\n' \
  033878c2e7f3f17282a5397a7bf3b07e72b666db880d34d43bd6bdad17092f46 \
  "$WORK_C/unbounded.tar.gz" | sha256sum --check -
tar -xzf "$WORK_C/unbounded.tar.gz" -C "$WORK_C"
chmod 0755 "$WORK_C/kubectl-unbounded"
kubectl unbounded version
```

Expected: CLI `2.93.0`, extension `22.0.0b8`, digest `OK`, Unbounded `0.8.0`.
The original CLI upgrade is recorded in Part 1.

The preview features were already Registered. For a new subscription only:

```bash
az feature register --subscription "$SUBSCRIPTION_ID" \
  --namespace Microsoft.ContainerService --name AKSFlexNodePreview
az feature register --subscription "$SUBSCRIPTION_ID" \
  --namespace Microsoft.ContainerService --name PutMachinePreview
az feature show --subscription "$SUBSCRIPTION_ID" \
  --namespace Microsoft.ContainerService --name AKSFlexNodePreview \
  --query properties.state -o tsv
az feature show --subscription "$SUBSCRIPTION_ID" \
  --namespace Microsoft.ContainerService --name PutMachinePreview \
  --query properties.state -o tsv
# Wait for both Registered before refreshing the provider.
az provider register --subscription "$SUBSCRIPTION_ID" \
  --namespace Microsoft.ContainerService --wait
az provider show --subscription "$SUBSCRIPTION_ID" \
  --namespace Microsoft.ContainerService --query registrationState -o tsv
```

Do not proceed until both features and the provider return Registered.
For retained C, skip registration and continue at step 7.

#### 1. Create the networking base

New environments only:

```bash
az group create --subscription "$SUBSCRIPTION_ID" \
  -n "$RG_C" -l "$LOCATION_C" -o none
az network vnet create --subscription "$SUBSCRIPTION_ID" \
  -g "$RG_C" -n "$VNET_C" -l "$LOCATION_C" \
  --address-prefixes 10.81.0.0/16 \
  --subnet-name aks --subnet-prefixes 10.81.1.0/24 -o none
az network vnet subnet create --subscription "$SUBSCRIPTION_ID" \
  -g "$RG_C" --vnet-name "$VNET_C" -n flex \
  --address-prefixes 10.81.2.0/24 -o none
VNET_ID_C=$(az network vnet show --subscription "$SUBSCRIPTION_ID" \
  -g "$RG_C" -n "$VNET_C" --query id -o tsv)
AKS_SUBNET_C=$(az network vnet subnet show --subscription "$SUBSCRIPTION_ID" \
  -g "$RG_C" --vnet-name "$VNET_C" -n aks --query id -o tsv)
FLEX_SUBNET_C=$(az network vnet subnet show --subscription "$SUBSCRIPTION_ID" \
  -g "$RG_C" --vnet-name "$VNET_C" -n flex --query id -o tsv)
az identity create --subscription "$SUBSCRIPTION_ID" \
  -g "$RG_C" -n "$CONTROL_IDENTITY_C" -l "$LOCATION_C" -o none
CONTROL_ID_C=$(az identity show --subscription "$SUBSCRIPTION_ID" \
  -g "$RG_C" -n "$CONTROL_IDENTITY_C" --query id -o tsv)
CONTROL_PRINCIPAL_C=$(az identity show --subscription "$SUBSCRIPTION_ID" \
  -g "$RG_C" -n "$CONTROL_IDENTITY_C" --query principalId -o tsv)
az role assignment create --subscription "$SUBSCRIPTION_ID" \
  --assignee-object-id "$CONTROL_PRINCIPAL_C" \
  --assignee-principal-type ServicePrincipal \
  --role "Network Contributor" --scope "$VNET_ID_C" -o none
```

Allow role propagation. This VNet-scoped control-plane role is separate from
the VM's pool-scoped agent role in step 5.

#### 2. Create the minimal AKS cluster

New environments only:

```bash
az aks create --subscription "$SUBSCRIPTION_ID" \
  -g "$RG_C" -n "$CLUSTER_C" -l "$LOCATION_C" \
  --tier free --kubernetes-version "$AKS_VERSION_C" \
  --nodepool-name systempool --node-count 1 \
  --node-vm-size Standard_D2as_v6 \
  --node-osdisk-type Managed --node-osdisk-size 32 \
  --network-plugin none --pod-cidr 10.83.0.0/16 \
  --vnet-subnet-id "$AKS_SUBNET_C" \
  --service-cidr 10.84.0.0/16 --dns-service-ip 10.84.0.10 \
  --enable-managed-identity --assign-identity "$CONTROL_ID_C" \
  --ssh-access disabled -o none
az aks show --subscription "$SUBSCRIPTION_ID" \
  -g "$RG_C" -n "$CLUSTER_C" \
  --query '{state:provisioningState,version:kubernetesVersion,networkPlugin:networkProfile.networkPlugin,tier:sku.tier}' -o table
az aks get-credentials --subscription "$SUBSCRIPTION_ID" \
  -g "$RG_C" -n "$CLUSTER_C" --admin --file "$KUBECONFIG"
chmod 0600 "$KUBECONFIG"
```

Expected: Succeeded, `1.36.2`, none, Free. Initial Node NotReady is expected
until a CNI is installed.

#### 3. Install Unbounded and SitePeering

New environments only:

```bash
kubectl unbounded install --timeout 5m
kubectl unbounded site init --name flex-site \
  --cluster-node-cidr 10.81.1.0/24 --cluster-pod-cidr 10.83.0.0/16 \
  --node-cidr 10.81.2.0/24 --pod-cidr 10.85.0.0/16
kubectl apply -f - <<'YAML'
apiVersion: net.unbounded-cloud.io/v1alpha1
kind: SitePeering
metadata:
  name: cluster-flex-private-l3
spec:
  sites:
    - cluster
    - flex-site
  meshNodes: true
  tunnelProtocol: Auto
YAML
kubectl -n unbounded-system rollout status \
  deployment/unbounded-net-controller --timeout=5m
kubectl -n unbounded-system rollout status \
  daemonset/unbounded-net-node --timeout=5m
kubectl get nodes -L unbounded-cloud.io/site -o wide
kubectl get sites,sitepeerings -o wide
```

Gate: network controller/DaemonSet healthy; managed Node Ready in Site
`cluster`. Check all auxiliary Pods after host join, not before;
see the Gantry observation in Part 3.

#### 4. Create the logical FlexNodes pool

New environments only. Continue only after the latest AKS operation reports
Succeeded. Do not add VMSS-only properties to the FlexNodes pool.

```bash
az aks operation show-latest --subscription "$SUBSCRIPTION_ID" \
  -g "$RG_C" -n "$CLUSTER_C" --query status -o tsv
az aks nodepool add --subscription "$SUBSCRIPTION_ID" \
  -g "$RG_C" --cluster-name "$CLUSTER_C" --name "$FLEX_POOL_C" \
  --vm-set-type FlexNodes --mode User --kubernetes-version "$AKS_VERSION_C" \
  --max-pods 250 --max-unavailable 1 -o none
AKS_ID_C=$(az aks show --subscription "$SUBSCRIPTION_ID" \
  -g "$RG_C" -n "$CLUSTER_C" --query id -o tsv)
POOL_ID_C="$AKS_ID_C/agentPools/$FLEX_POOL_C"
az resource show --subscription "$SUBSCRIPTION_ID" \
  --ids "$POOL_ID_C" --api-version 2026-05-02-preview \
  --query '{name:name,state:properties.provisioningState,type:properties.type,version:properties.orchestratorVersion}' -o table
kubectl get clusterrole,clusterrolebinding -o name | grep 'aks-flex-node-daemon'
kubectl auth can-i watch machineoperations.unbounded-cloud.io \
  --as=flexnode-guide-check --as-group=aks-flex-node-daemons
```

Expected: pool Succeeded/FlexNodes/`1.36.2`; daemon role and binding exist;
authorization returns yes.

#### 5. Create the CPU VM and assign its agent role

New environments only. Replace the SSH source IP; the existing public SSH key
must exist. Do not expose SSH to `0.0.0.0/0`.

```bash
export RUNNER_PUBLIC_IP="<current-runner-ipv4>"
test -f "$HOME/.ssh/id_rsa.pub"
az network nsg create --subscription "$SUBSCRIPTION_ID" \
  -g "$RG_C" -n aksflex-arm-test-flex-nsg -l "$LOCATION_C" -o none
az network nsg rule create --subscription "$SUBSCRIPTION_ID" \
  -g "$RG_C" --nsg-name aksflex-arm-test-flex-nsg -n AllowRunnerSSH \
  --priority 1000 --direction Inbound --access Allow --protocol Tcp \
  --source-address-prefixes "$RUNNER_PUBLIC_IP/32" \
  --source-port-ranges '*' --destination-address-prefixes '*' \
  --destination-port-ranges 22 -o none
az network public-ip create --subscription "$SUBSCRIPTION_ID" \
  -g "$RG_C" -n aksflex-cpu-c-pip -l "$LOCATION_C" \
  --sku Standard --allocation-method Static -o none
az network nic create --subscription "$SUBSCRIPTION_ID" \
  -g "$RG_C" -n aksflex-cpu-c-nic -l "$LOCATION_C" \
  --subnet "$FLEX_SUBNET_C" --network-security-group aksflex-arm-test-flex-nsg \
  --public-ip-address aksflex-cpu-c-pip --accelerated-networking true -o none
NIC_ID_C=$(az network nic show --subscription "$SUBSCRIPTION_ID" \
  -g "$RG_C" -n aksflex-cpu-c-nic --query id -o tsv)
az vm create --subscription "$SUBSCRIPTION_ID" \
  -g "$RG_C" -n "$VM_C" -l "$LOCATION_C" --size Standard_D4as_v6 \
  --image Canonical:ubuntu-24_04-lts:server:24.04.202611170 \
  --nics "$NIC_ID_C" --admin-username azureuser \
  --ssh-key-values "$HOME/.ssh/id_rsa.pub" \
  --os-disk-size-gb 32 --storage-sku StandardSSD_LRS \
  --assign-identity '[system]' -o none
HOST_PRINCIPAL_C=$(az vm show --subscription "$SUBSCRIPTION_ID" \
  -g "$RG_C" -n "$VM_C" --query identity.principalId -o tsv)
az role assignment create --subscription "$SUBSCRIPTION_ID" \
  --assignee-object-id "$HOST_PRINCIPAL_C" \
  --assignee-principal-type ServicePrincipal \
  --role "$FLEX_AGENT_ROLE" --scope "$POOL_ID_C" -o none
az role assignment list --subscription "$SUBSCRIPTION_ID" \
  --assignee-object-id "$HOST_PRINCIPAL_C" --role "$FLEX_AGENT_ROLE" \
  --scope "$POOL_ID_C" --fill-principal-name false \
  --fill-role-definition-name false \
  --query '[].{scope:scope,role:roleDefinitionId}' -o table
VM_IP_C=$(az network public-ip show --subscription "$SUBSCRIPTION_ID" \
  -g "$RG_C" -n aksflex-cpu-c-pip --query ipAddress -o tsv)
printf 'Host: %s; cluster resource: %s\n' "$VM_IP_C" "$AKS_ID_C"
ssh "azureuser@$VM_IP_C"
```

Require a running four-vCPU Ubuntu 24.04 host, managed identity and the agent
role at the exact pool scope. Allow role propagation. No Azure CLI is needed
on the VM.

#### 6. Bootstrap on the CPU VM as root

Set the cluster resource ID to step 5's value. This block changes the host:

```bash
sudo -i
set -euo pipefail
hostname
df -BG /var/lib
apt-get update
apt-get install -y curl tar jq systemd-container nftables util-linux
export AKS_RESOURCE_ID="<full-resource-id-of-the-new-C-cluster>"
export FLEX_POOL_NAME=aksflexnodes AKS_FLEX_NODE_VERSION=v0.2.0
install -d -m 0700 /run/aks-flex-node-bootstrap
curl --fail --location --retry 3 --connect-timeout 20 --max-time 300 \
  -o /run/aks-flex-node-bootstrap/bootstrap.sh \
  "https://raw.githubusercontent.com/Azure/AKSFlexNode/$AKS_FLEX_NODE_VERSION/scripts/bootstrap.sh"
chmod 0700 /run/aks-flex-node-bootstrap/bootstrap.sh
bash -n /run/aks-flex-node-bootstrap/bootstrap.sh
timeout 900 bash /run/aks-flex-node-bootstrap/bootstrap.sh \
  --auth msi --fetch-bootstrap-data \
  --cluster-resource-id "$AKS_RESOURCE_ID" --agent-pool-name "$FLEX_POOL_NAME" \
  --agent-version "$AKS_FLEX_NODE_VERSION" \
  --agent-sha256 b29a9f8f2d3ba11aa616f9fc6c0dd16d0ef5639b3ef35851671b3869b3855a2d
stat -c '%a %U:%G %n' /etc/aks-flex-node/config.json
systemctl is-active aks-flex-node-agent
systemctl is-enabled aks-flex-node-agent
machinectl list --no-pager
systemctl -M kube1 is-active kubelet containerd
rm -f -- /run/aks-flex-node-bootstrap/bootstrap.sh
install -d -m 0755 /var/lib/aks-flex-node
install -m 0600 /dev/null /var/lib/aks-flex-node/first-boot-complete
```

Expected: bootstrap exit `0`, fresh RP data, ensure-machine `status=ok`,
config `600 root:root`, active/enabled agent, active worker services.
The tagged `v0.2.0` script only verifies the archive digest when supplied;
the explicit SHA256 above is the safety addition used in this test.
The marker is not proof of ARM/Node readiness.
Exit the root shell and SSH session before continuing on the workstation.

#### 7. Verify ARM and Kubernetes independently

Also the retained-C entry point after step 0:

```bash
AKS_ID_C=$(az aks show --subscription "$SUBSCRIPTION_ID" \
  -g "$RG_C" -n "$CLUSTER_C" --query id -o tsv)
POOL_ID_C="$AKS_ID_C/agentPools/$FLEX_POOL_C"
az aks get-credentials --subscription "$SUBSCRIPTION_ID" \
  -g "$RG_C" -n "$CLUSTER_C" --admin --file "$KUBECONFIG" --overwrite-existing
chmod 0600 "$KUBECONFIG"
az resource show --subscription "$SUBSCRIPTION_ID" \
  --ids "$POOL_ID_C" --api-version 2026-05-02-preview \
  --query '{name:name,state:properties.provisioningState,type:properties.type,version:properties.orchestratorVersion}' -o table
az aks machine list --subscription "$SUBSCRIPTION_ID" \
  -g "$RG_C" --cluster-name "$CLUSTER_C" --nodepool-name "$FLEX_POOL_C" \
  --query '[].{name:name,state:properties.provisioningState,nodeName:properties.kubernetes.nodeName,version:properties.kubernetes.currentOrchestratorVersion}' -o table
az resource show --subscription "$SUBSCRIPTION_ID" \
  --ids "$POOL_ID_C/machines/$VM_C" --api-version 2026-05-02-preview \
  --query '{name:name,state:properties.provisioningState,kubernetes:properties.kubernetes}' -o json
kubectl wait --for=create "node/$VM_C" --timeout=5m
kubectl wait --for=condition=Ready "node/$VM_C" --timeout=5m
kubectl get nodes -L unbounded-cloud.io/site,net.unbounded-cloud.io/site -o wide
kubectl get sites,sitepeerings -o wide
kubectl -n unbounded-system wait --for=condition=Ready pods --all --timeout=2m
kubectl -n unbounded-system get pods -o wide
```

Gate: matching Machine/Node name, Machine Succeeded/current version `1.36.2`,
Node Ready/Site `flex-site`, and healthy networking components.

#### 8. Repeat the node-pinned networking test

From the repository root, using C's dedicated kubeconfig. Inspect any existing
smoke namespace before applying. For another host/pool, adjust the fixture's
nodeSelectors first.

```bash
kubectl apply --dry-run=client -f flexnode-c-network-smoke.yaml
kubectl apply -f flexnode-c-network-smoke.yaml
kubectl -n flexnode-guide-smoke wait --for=condition=Ready pods --all --timeout=5m
kubectl -n flexnode-guide-smoke get pods,services -o wide
NS_C=flexnode-guide-smoke
MANAGED_NODE_C=$(kubectl get nodes -l agentpool=systempool \
  -o jsonpath='{.items[0].metadata.name}')
test "$(kubectl -n "$NS_C" get pod managed-http -o jsonpath='{.spec.nodeName}')" = "$MANAGED_NODE_C"
test "$(kubectl -n "$NS_C" get pod flex-http -o jsonpath='{.spec.nodeName}')" = "$VM_C"
MANAGED_IP_C=$(kubectl -n "$NS_C" get pod managed-http -o jsonpath='{.status.podIP}')
FLEX_IP_C=$(kubectl -n "$NS_C" get pod flex-http -o jsonpath='{.status.podIP}')
MANAGED_SVC_C=$(kubectl -n "$NS_C" get svc managed-http -o jsonpath='{.spec.clusterIP}')
FLEX_SVC_C=$(kubectl -n "$NS_C" get svc flex-http -o jsonpath='{.spec.clusterIP}')
check_http_c() {
  local pod=$1 url=$2 expected=$3 body
  body=$(kubectl -n "$NS_C" exec "$pod" -- wget -T 10 -qO- "$url")
  printf '%s -> %s: %s\n' "$pod" "$url" "$body"
  if [ "$body" != "$expected" ]; then
    printf 'Unexpected HTTP body; expected %s\n' "$expected" >&2
    return 1
  fi
}
check_http_c managed-http "http://$FLEX_IP_C:8080" flex-ok
check_http_c managed-http "http://$FLEX_SVC_C:8080" flex-ok
check_http_c flex-http "http://$MANAGED_IP_C:8080" managed-ok
check_http_c flex-http "http://$MANAGED_SVC_C:8080" managed-ok
check_http_c managed-http \
  http://flex-http.flexnode-guide-smoke.svc.cluster.local:8080 flex-ok
check_http_c flex-http \
  http://managed-http.flexnode-guide-smoke.svc.cluster.local:8080 managed-ok
for pod in managed-http flex-http; do
  for service in kubernetes.default.svc.cluster.local \
    managed-http.flexnode-guide-smoke.svc.cluster.local \
    flex-http.flexnode-guide-smoke.svc.cluster.local; do
    kubectl -n "$NS_C" exec "$pod" -- nslookup "$service"
  done
  kubectl -n "$NS_C" logs "$pod" | grep -F 'server ready'
done
```

Gate: six exact HTTP bodies, six successful DNS lookups to the expected current
Service IPs, correct node placement, and both startup log messages.
Discover IPs dynamically; the original test's Pod/Service IPs may change.

#### 9. Clean the smoke test, retain C

Only delete the verified test namespace, not shared workloads:

```bash
kubectl delete namespace flexnode-guide-smoke --wait=true --timeout=2m
test -z "$(kubectl get namespace flexnode-guide-smoke --ignore-not-found -o name)"
kubectl wait --for=condition=Ready "node/$VM_C" --timeout=2m
kubectl -n unbounded-system wait --for=condition=Ready pods --all --timeout=2m
az aks machine list --subscription "$SUBSCRIPTION_ID" \
  -g "$RG_C" --cluster-name "$CLUSTER_C" --nodepool-name "$FLEX_POOL_C" \
  --query '[].{name:name,state:properties.provisioningState,version:properties.kubernetes.currentOrchestratorVersion}' -o table
rm -f -- "$WORK_C/kubeconfig-c" "$WORK_C/unbounded.tar.gz" \
  "$WORK_C/kubectl-unbounded" "$WORK_C/LICENSE" "$WORK_C/NOTICE"
rmdir -- "$WORK_C"
export PATH="$PREVIOUS_PATH_C"
if [ -n "$PREVIOUS_KUBECONFIG_C" ]; then
  export KUBECONFIG="$PREVIOUS_KUBECONFIG_C"
else
  unset KUBECONFIG
fi
```

If the directory contains unexpected files, inspect instead of recursively
deleting it. Remove test-only host logs, but keep runtime config, worker and
marker. Full teardown is separate; see Part 3.

## Part 3: Troubleshooting and precautions

### ARM registration and host availability

| Symptom | Check / safe action |
| --- | --- |
| Portal Node exists but is NotReady/Unknown | Resolve the exact Azure VM resource and live heartbeat. Node/ResourceSlice objects can outlive a VM; see the A10 recreation record. |
| Quota appears sufficient but VM cannot be created | Distinguish family/regional/Spot quota, subscription SKU restrictions and transient capacity. The C `D4s_v6` rejection was availability, not quota exhaustion. |
| B pool requires `networkPlugin=none` | Verify CLI/extension/features/provider and retain API/request IDs. Both tested APIs still rejected B; do not replace CNI or infer all Azure CNI attachment is unsupported. |
| Machine `AuthorizationFailed` | Check selected VM identity, exact cluster/pool IDs, pool-scoped Flex Node Agent Role, and propagation. Reader/Cluster User roles do not replace it. |
| Node Ready but no successful ARM Machine | Treat Kubernetes joining and ARM registration separately. Require direct Machine state/version evidence; do not suppress best-effort failures. |
| Daemon RBAC appears missing | Check after pool creation. C's role/binding appeared automatically; do not patch based only on an earlier pre-pool check. |
| Bootstrap fails or times out | Inspect agent, `kube1`, Machine and Node before retry/reset: host mutation may already have occurred. Fetch fresh RP data rather than reusing expired tokens. |
| Agent appears inactive | Check `aks-flex-node-agent.service`, not nonexistent `aks-flex-node.service`; check worker services separately. |

Targeted host checks:

```bash
sudo systemctl is-active aks-flex-node-agent
sudo systemctl is-enabled aks-flex-node-agent
sudo machinectl list --no-pager
sudo systemctl -M kube1 is-active kubelet containerd
sudo stat -c '%a %U:%G %n' /etc/aks-flex-node/config.json
df -BG /var/lib
```

### Networking and bootstrap observations

| Symptom | Check / safe action |
| --- | --- |
| New C managed Node NotReady | Expected before CNI installation. Verify Unbounded controller/node DaemonSet and Site membership before joining the host. |
| Gantry `/readyz` HTTP 503 | In C, logs initially reported no peer. Both Gantry Pods became Ready after the second node joined, without probe/config/RBAC changes. This observation is not proof that every 503 has that cause. |
| Pod IP works but ClusterIP/DNS fails | Verify Site CIDRs/peering, kube-proxy, Service endpoints and target DNS IP. Historical Azure CNI uses `aks-flex-system/kube-proxy-flexnode`; C uses Unbounded's Flex-site kube-proxy. Do not mix them. |
| `kubectl logs`/`exec` proxy error | Check API-server/proxy-to-kubelet connectivity independently of outbound API HTTPS. Local runtime logs can diagnose a workload but do not prove callback networking passes. |
| Peering or private routing fails | Verify both directions, Connected/FullyInSync and effective NIC routes. C's same-VNet topology needs no extra peering. |
| Namespace + Pods server dry-run returns namespace not found | Server dry-run does not persist the Namespace. Client dry-run the fixture, then apply it normally; this is not a CNI failure. |
| Artifact download TLS EOF | C's bounded IPv4/retry download succeeded. Check the pinned digest before extracting; never bypass checksum verification. |
| Preflight warns about host Docker/containerd/kubelet | A new bare host may not have these host services. Verify kubelet/containerd inside `kube1`, and review other warnings individually. |
| Insufficient disk | Require at least 8 GiB free under `/var/lib` for this guide; the tested host used a 32 GiB OS disk. |

Diagnostic commands, using the intended cluster context:

```bash
kubectl get nodes -o wide
kubectl get sites,sitepeerings -o wide
kubectl -n unbounded-system get pods -o wide
kubectl -n unbounded-system logs deployment/unbounded-net-controller --tail=50
kubectl -n flexnode-guide-smoke get pods,services,endpointslices -o wide
az network vnet peering list -g "<network-rg>" --vnet-name "<vnet>" -o table
az network nic show-effective-route-table --ids "<nic-id>" -o table
```

### A10 CUDA / GRID driver recovery

These are **historical A10 repair findings**, not required steps for C's CPU
test or instructions to carry unchanged into a later GPU preview release.

| Symptom | Check / safe action |
| --- | --- |
| Host GRID driver fails | NVadsA10 v5 is vGPU. Check image/preinstalled-driver conflicts and security prerequisites; use Microsoft-supported GRID, not the old `570.211.01` recipe or open-module `-M open` path. |
| Host `nvidia-smi` works, worker/plugin fails | Inspect `/usr/bin/nvidia-smi` and CUDA/NVML libraries inside `kube1` and the plugin's `/driver-root` view. Host success alone is insufficient. |
| `libnvidia-ml.so.1: not found` in DRA init | Inspect the actual installed `580.178.04` library paths under `/run/host-nvidia/0`. Relative links worked through the driver's mounted root; hardcoded absolute links did not. |
| DRA DaemonSet absent on A10 | Check `nvidia.com/gpu.present=true`, served DRA APIs and controller scheduling on a managed node. |
| GPU Operator stuck in driver-validation | In the A move, copy/repair worker driver visibility first, verify `chroot /host /usr/bin/nvidia-smi`, then recreate only the affected validator Pod to redetect the preinstalled driver. |
| DRA and device plugin both expose GPU | Do not allocate the same device through both APIs concurrently. Do not uninstall cluster-wide components needed by other nodes. |

**Root cause:** The host's GRID driver was working, but the Flex Node worker
lacked `nvidia-smi` and the DRA container uses the worker filesystem mounted at
`/driver-root`. An absolute symlink to `/run/host-nvidia/0/...` resolves against
the container's `/`, not the mounted worker. The relative link keeps resolution
inside `/driver-root`. The successful retest used GRID `580.178.04`.

#### Repair the worker manually

1. On `aksflexgpu-a10-01`, confirm that host `nvidia-smi` reports the A10 and
   note the installed GRID version. Verify `kube1` is running. If the host
   check fails, diagnose the host driver before changing the worker.
2. Inside `kube1`, confirm the matching `libcuda.so.<version>` and
   `libnvidia-ml.so.<version>` exist under `/run/host-nvidia/0`. If the mount or
   files are missing, diagnose the agent/runtime mount; do not create dangling
   links or install a second driver in the worker.
3. In `kube1`, point the versioned symlinks for both libraries at those files:
   use `../../../run/host-nvidia/0/` from `/usr/lib/x86_64-linux-gnu` and
   `../run/host-nvidia/0/` from `/usr/lib64`. In each directory, the `.so.1`
   link points to the versioned filename, and `.so` points to `.so.1`. Use
   the verified version and inspect existing files before changing any links;
   do not overwrite regular files.
4. If `kube1` lacks `/usr/bin/nvidia-smi`, copy it from the A10 VM host into the
   same path in `kube1`. Run it in the worker and confirm that it reports the
   same GPU and driver as the host.

#### Verify from Kubernetes

1. Use the intended A/B context. For DRA, check the `gpus` container on the
   A10 node, not the controller. Check that the CUDA/NVML `.so.1` links resolve
   under `/driver-root/usr/lib/x86_64-linux-gnu` inside that container.
2. If the plugin is still stuck in init, inspect its init logs, then recreate
   only the affected A10 plugin Pod after the worker fix. If GPU Operator's
   validator is stuck in `driver-validation`, confirm its mounted driver path,
   then recreate only that validator Pod. Keep the preinstalled driver and
   do not roll out or reinstall GPU components cluster-wide for this repair.
3. Require the A10 DRA plugin `2/2 Ready`, fresh ResourceSlices for that node,
   and a newly run [A10-pinned VectorAdd workload](#gpu-validation-choose-the-allocation-path)
   that exits `0` with `Test PASSED`. Worker `nvidia-smi` alone does not prove CUDA.

### Safety, cleanup, and interpretation

- **Preview, not production:** no production/SLA claim follows from these tests.
  The one-node Free-tier C topology is only an evaluation setup.
- **Identity and secrets:** keep generated `config-A.json`, `config-B.json`,
  runtime configs, tokens, signed URLs and admin kubeconfigs out of commits/log
  exports. Runtime config must be `0600 root:root`; protect any raw logs.
- **Fresh bootstrap:** select one Azure auth mode and use fresh cluster-issued
  data. C used managed identity and the pool-scoped agent role, not old local
  token configuration or generic Reader permissions.
- **Separate state surfaces:** Azure VM, ARM pool/Machine, Kubernetes Node,
  host agent, nspawn worker and workload are distinct. Verify the relevant
  surface rather than treating one Ready result as proof of all others.
- **Context and host scope:** explicitly select source/target kubeconfigs,
  subscription, resource group and host. C did not reset or migrate A10.
- **Networking:** use nonoverlapping routed ranges. Outbound API HTTPS is not
  proof of Pod/Service routing or kubelet callbacks. C's Unbounded success does
  not settle the Azure CNI pool API discrepancy.
- **Movement:** cordon/drain first, respect workload disruption policies,
  serialize operations per host, and remove source Node/residual Machine state
  according to the selected release. Do not bulk approve stale CSRs.
- **Cleanup:** remove only verified test resources. Do not use the historical
  GPU `cleanup.sh` for C. Full C drain/reset/uninstall and RG deletion were not
  tested and require separate approval after checking for shared resources.
- **Billing:** C and its CPU VM, disks and public-IP/load-balancer networking
  remain billable; Free tier removes only the control-plane fee. A10 is also
  retained; Spot may be evicted.
- **Future GPU test:** C's CPU pass does not certify GPU. Revalidate the chosen
  image/driver/kernel/agent/CNI/runtime/GPU stack combination and node-pinned
  workload; do not mix the historical T4, A10 and newer upstream A100 recipes.

### References

- [Microsoft Learn: Flex nodes overview](https://learn.microsoft.com/en-us/azure/aks/flex-nodes-for-aks-overview)
- [Prepare/select a cluster, including existing Azure CNI](https://learn.microsoft.com/en-us/azure/aks/prepare-aks-cluster-for-flex-nodes#create-or-select-an-aks-cluster)
- [Flex nodes networking concepts](https://learn.microsoft.com/en-us/azure/aks/flex-nodes-networking-concepts)
- [Operator guide tested for C](https://github.com/Azure/AKSFlexNode/blob/0573e4324bbf57e3e57dba97c72d2fcb08ce631b/docs/usage/getting-started.md)
- [Current operations guide](https://github.com/Azure/AKSFlexNode/blob/main/docs/usage/operations.md)
- [Microsoft NVIDIA driver guidance](https://learn.microsoft.com/en-us/azure/virtual-machines/linux/n-series-driver-setup)
- [AKS DRA/vGPU lab reference](https://github.com/Azure/AKS/blob/master/website/blog/2026-03-06-dra-with-vGPUs-on-aks/index.md)
- [Current upstream GPU lab](https://github.com/Azure/AKSFlexNode/blob/main/docs/labs/gpu-node-setup.md)

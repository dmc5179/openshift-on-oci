# OC3 results: Oracle Autoscaler Operator on a disconnected FIPS cluster

Date: 2026-11-17/18. Plan: [`docs/test-plans/oc3-autoscaler-disconnected-test-plan.md`](../test-plans/oc3-autoscaler-disconnected-test-plan.md).
Cluster: OC3 cluster of record (OpenShift 4.22.22, Agent-based, `platform: external`, FIPS, mirror registry with `NeverContactSource`, 3 control plane + 3 compute).
Code: fork `dmc5179/oci-openshift` branch `disconnected` (633b84a), `create-autoscaler-operator` (Day 1) stack, with the artifacts staged by hand in Object Storage.

## Summary

The operator installed and scaled a node pool 0 → 1 → 0 with no internet access from the cluster. Four findings for Oracle. One is a network configuration issue reported to Oracle privately, and another (Cluster API CRD conflict) sets ClusterVersion `Failing=True` for as long as the autoscaler is installed.

## Results

| Question | Result |
|---|---|
| Install with no internet access from the cluster | ✅ The provider-installer Job fetched all three manifests through the staged PAR, with 0 requests to github.com or kubernetes.github.io, and Completed in 80 s. cert-manager, Cluster API, CAPOCI, the operator and cluster-autoscaler all reached Running. All 8 images resolved through the mirror; 0 image-pull failures. `OCIClusterAutoscaler` is Ready. |
| Scale up from 0 | ✅ Machine created 86 s after the pod went Pending; OCI instance RUNNING at 128 s; node Ready at 395 s, with no manual CSR approval and no taints. ❌ A pod requesting more than 4 CPUs never triggers it (finding 1). |
| Node joins the FIPS cluster correctly | ✅ It booted the 9.8.20261026 qcow2, moved to the cluster's RHCOS 9.8.20261103-0 (kubelet v1.35.9), and the worker MCP reached 4/4 Updated. ⚠️ The direct SSH check (FIPS, registries, chrony) didn't run: the bastion couldn't reach the autoscaled node over SSH (related to finding 2). The MCP result implies the cluster's MachineConfigs were applied. |
| CAPOCI in the OC3 realm | ✅ It created the instance using the control-plane dynamic group, with no IAM change. |
| Scale down | ✅ After the workload was deleted, the node was drained and removed in about 17 min (default unneeded time), and the instance was TERMINATED. |
| Cleanup | ✅ The documented cleanup (fork `docs/AUTOSCALER.md`) exited 0; the stack destroyed 3 resources; the staging bucket and PARs were deleted. ⚠️ It also deleted two OpenShift-owned CRDs (finding 3). The CVO recreated them about 2 min later. |

## Findings

1. **Scale-from-zero CPU capacity uses OCPUs, not vCPUs.** The MachineDeployment annotation `capacity.cluster-autoscaler.kubernetes.io/cpu` is `"4"` for a 4-OCPU VM.Standard.E5.Flex, which has 8 vCPUs (the existing 4-OCPU-class workers show 11.5 CPU allocatable). With the pool at 0, the autoscaler underestimates a new node by half: a pod requesting 6.5 CPU was rejected ("Insufficient cpu") and no Machine was created. A 3-CPU pod scaled up normally.
2. **Network configuration of autoscaled workers.** A network configuration issue affecting autoscaled worker instances, reported to Oracle privately. Details are withheld here until Oracle has addressed it.
3. **The Cluster API core components overwrite OpenShift's own IPAM CRDs.** CAPI v1.14.0 `core-components.yaml` contains `ipaddressclaims` and `ipaddresses.ipam.cluster.x-k8s.io`, which OpenShift ships through the CVO (`0000_30_cluster-api_04_crd.core-cluster-api.yaml`). After the provider-installer applied them, ClusterVersion went `Failing=True` ("Could not update customresourcedefinition ipaddressclaims.ipam.cluster.x-k8s.io … the object is invalid") and stayed failing while the autoscaler was installed. That's likely to block or confuse upgrades. The documented cleanup then deleted both CRDs (they carry the CAPI provider labels). The CVO recreated them and `Failing` cleared about 2 min after cleanup.
4. **Version skew.** Chart 9.40.0 deploys cluster-autoscaler v1.31.0 on Kubernetes 1.35 (OpenShift 4.22). It worked here, but cluster-autoscaler is meant to match the cluster's minor version.

Also noted:
- **What a disconnected install needs** (undocumented today):
  - images: cert-manager controller, cainjector and webhook v1.16.3; `cluster-api-controller:v1.14.0`; `cluster-api-oci-controller:v0.24.0`; `cluster-autoscaler:v1.31.0`; `openshift-oracle-capi-autoscaling:latest` (a moving tag); `origin-cli:4.22`;
  - artifacts: the three manifests plus the chart and a trimmed `index.yaml` with a relative URL;
  - the RHCOS OpenStack qcow2 matching the release, from `openshift-install coreos print-stream-json`.
- The Day 1 stack accepts the artifact URLs but can't host them.

## Cluster state after the test

6 nodes Ready, all MCPs Updated, no degraded cluster operators, ClusterVersion `Available=True` and `Failing=False`. No CRDs, webhooks or namespaces remain beyond the pre-test snapshot. No autoscaler instances are left.

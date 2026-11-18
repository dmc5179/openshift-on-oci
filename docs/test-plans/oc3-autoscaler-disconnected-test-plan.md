# Test plan: Oracle Autoscaler Operator on the disconnected OC3 FIPS cluster

**Status:** draft for Dan's review (2026-11-17). Not run.
**Why now:** RFE-10172 (day-2 node addition with `oc adm node-image` on OCI) was closed. Red Hat's position is that the recommended day-2 node path on OCI is Oracle's Autoscaler Operator, with gaps going to Oracle. The operator has never run in OC3: test J was cancelled under the node-image-only rule. This test replaces J.
**Cluster:** the OC3 FIPS cluster of record (OpenShift 4.22.22, Agent-based, `platform: external`, mirror registry with `NeverContactSource`, 3 control plane + 3 compute).
**Code:** fork `dmc5179/oci-openshift` branch `disconnected` (633b84a or later), `create-autoscaler-operator` (Day 1) stack. It accepts `provider_artifacts_base_url`, `cluster_autoscaler_repository_url` and `provider_installer_image`, but has no artifact-hosting module, so the artifacts are staged by hand.

## Questions it answers

1. Can the operator be installed and scale a node pool in OC3 **with no internet access from the cluster** (only the mirror and staged artifacts)?
2. Does an autoscaled node (RHCOS qcow2 plus pointer ignition through CAPOCI) boot, pivot to the cluster's RHCOS version, and join as a Ready worker in a FIPS cluster?
3. Does Cluster API Provider OCI work in the OC3 realm (endpoints, instance principals)?
4. Scale-down: is the node drained and the instance terminated?
5. What exactly has to be mirrored and staged? This is the input for the Oracle doc item 3 and for docs.

Out of scope: bare metal autoscaling, and performance.

## Prerequisites (done from the bastion, which has egress)

| # | Item | Notes |
|---|---|---|
| P1 | Mirror the operator images with oc-mirror (additional images) | cert-manager controller, cainjector, webhook (v1.16.3); `cluster-api-controller` (v1.14.0); `cluster-api-oci-controller` (v0.24.0); the cluster-autoscaler image the Helm chart renders (to be determined from the pinned chart version); `origin-cli:4.22`; the autoscaling operator image. Add them to the stack's ITMS or an extra ITMS with `NeverContactSource`. |
| P2 | Stage the artifacts in Object Storage behind a read PAR | cert-manager.yaml, Cluster API core-components.yaml, CAPOCI infrastructure-components.yaml (at the stack's pinned versions), plus the Helm `index.yaml` and chart tarball. Its base URL goes into `provider_artifacts_base_url` and `cluster_autoscaler_repository_url`. |
| P3 | RHCOS node image | Download the RHCOS 4.22 OpenStack qcow2 that matches the release (from the release's stream metadata, `openshift-install coreos print-stream-json`), upload it to Object Storage, create a read PAR, and set it as `autoscaler_node_image_source_uri`. Record which artifact and version were used; there's no doc for this. |
| P4 | IAM | Check that the worker or control plane dynamic group can create instances and VNICs, and attach volumes, for CAPOCI. The control plane policy has `manage instance-family` and `manage virtual-network-family`. Confirm which identity CAPOCI uses. |
| P5 | Tenancy limits | Instance quota for at least 1 extra VM.Standard.E5.Flex in the compartment. |

## Steps

1. Snapshot the cluster state (nodes, MachineSets, COs, MCPs) to `~/archive/`.
2. Apply the `create-autoscaler-operator` stack with existing network and cluster IDs, target shape, `autoscaler_node_image_source_uri` (P3), `provider_artifacts_base_url` and `cluster_autoscaler_repository_url` (P2), `provider_installer_image` (mirror path of origin-cli 4.22), and node pool min 0 / max 1.
3. `terraform output -raw autoscaling_manifest > autoscaling.yml`, then `oc apply -f autoscaling.yml`.
4. Watch the provider-installer Job. Expect no requests to github.com or kubernetes.github.io; check the Job logs and node journals for any public fetch.
5. Check that cert-manager, CAPI, CAPOCI and cluster-autoscaler pods are Running, and that every image came from `mirror.sim.internal`.
6. Scale up: deploy a workload that can't be scheduled on the 3 existing workers (CPU requests). Expect a Machine and OCIMachine, a new OCI instance, and a CSR to approve if not auto-approved. The node must be Ready, run the cluster's RHCOS version (4.22.22 after the MCO pivot), and have `fips_enabled=1`, `blocked = true` registries and chrony on 169.254.169.254.
7. Scale down: delete the workload. Expect the node to be cordoned, drained and deleted, and the instance terminated.
8. Clean up following the fork's `docs/AUTOSCALER.md` "Cleanup" section (remove CAPI/CAPOCI and the autoscaler), delete the staged objects, PARs and the imported image, and confirm the cluster is back to the snapshot.

## What gets recorded

- Pass or fail per question above, with timings (time to node Ready).
- The complete image and artifact list that had to be mirrored or staged.
- Every place a public endpoint was attempted (expect none).
- Gaps for the Oracle doc item 3 update and the Red Hat docs (OSDOCS-23407).

## Risks

- Installs cert-manager, Cluster API and CAPOCI onto the cluster of record. Cleanup is documented, but CRDs and webhooks can linger. Snapshot first, and follow the cleanup section exactly.
- An autoscaled node may need CSR approval, or may fail to join (ignition pointer to `api-int:22623` must be reachable from the node subnet). Failure is a finding, not a cluster risk.
- The RHCOS qcow2 version will differ from 4.22.22. The node pivots during first boot, and that pull must come from the mirror.

## Estimate

About half a day: P1–P3 staging (mirroring is the longest step) about 2 h, steps 2–7 about 1.5 h, cleanup about 30 min.

## Decisions for Dan

1. Approve an exception to the node-image-only rule for this test. The autoscaler boots a qcow2 image with pointer ignition, but it is now Red Hat's recommended path on OCI.
2. Day 1 stack (planned) or Day 0 flag on the create-cluster stack?
3. Run it on the FIPS cluster of record, or wait for a spare cluster?

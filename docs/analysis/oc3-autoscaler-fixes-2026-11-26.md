# OC3: autoscaler fixes and NTP no-reboot test (2026-11-26)

Cluster: OC3 cluster of record (OpenShift 4.22.22, Agent-based, `platform: external`, FIPS, mirror registry with `NeverContactSource`). Earlier run and findings: [`oc3-autoscaler-test-results.md`](oc3-autoscaler-test-results.md).
Code: a local test branch = upstream `oracle-quickstart/oci-openshift` v1.6.2 + our PRs #92 to #100 and #102 + the fork's autoscaler air-gap commits + the fixes below. Not pushed.

## Results

| Test | Result |
|---|---|
| Cluster API IPAM CRD conflict (finding 3 of the 11-18 run) | **Fixed, and it took two changes.** (1) Filter `ipaddressclaims` and `ipaddresses.ipam.cluster.x-k8s.io` out of the CAPI `core-components.yaml` before `oc apply`. (2) Skip both CRDs in the provider-installer's follow-up loop, which annotates every CRD labelled `cluster.x-k8s.io/provider=cluster-api` and re-points its conversion webhook service. With only (1), ClusterVersion still went `Failing` (`UpdatePayloadResourceInvalid … ipaddressclaims`). With both, the re-run Job touched neither CRD, ClusterVersion stayed `Failing=False` (checked at 1 and 5 min), and the documented cleanup no longer deletes them. |
| Network configuration of autoscaled workers (finding 2) | **Fixed** in the local branch. Details shared with Oracle privately. An autoscaled node then passed direct checks over SSH: `fips_enabled=1`, crypto policy FIPS, 32/32 `registries.conf` entries blocked, chrony on 169.254.169.254 with no pool line, RHCOS matching the cluster. |
| Scale-from-zero CPU capacity (finding 1) | **Cause confirmed; the fix is in the operator.** Overriding the MachineDeployment annotation `capacity.cluster-autoscaler.kubernetes.io/cpu` from 4 (OCPUs) to 8 (vCPUs) let a 6.5-CPU pod scale up from zero: Machine at 86 s, node Ready at 409 s. The operator reset the annotation to 4 about a minute later. The CRD defines `shapeConfig.cpus` as OCPUs and the operator copies it into the annotation, so the stack can't fix it. |
| NTP change without a reboot (RFE-10173, PR #93) | **Works.** A node disruption policy on the `MachineConfiguration` (`/etc/chrony.conf` → restart `chronyd.service`) applied a `chrony.conf` change to all workers in about 90 s with no reboot, and chrony stayed synced. The revert also applied without a reboot. OpenShift has no default disruption policy for `/etc/chrony.conf`, so without this rule a day-2 chrony change reboots the nodes. |

## Cluster state after the tests

Everything was reverted: autoscaler removed with the documented cleanup, the Day 1 stack destroyed, the staging bucket deleted, test namespaces and the disruption-policy rule removed. Comparing against the pre-test snapshot: no CRDs, webhooks or namespaces added or removed. 6 nodes Ready, ClusterVersion `Available=True`, `Failing=False`, no degraded operators.

## Note on the IPAM CRDs

When the CVO recreates `ipaddressclaims` and `ipaddresses` (as it did after the 11-18 cleanup, and again today after we deleted the altered copies), they have conversion `None` and no CAPI labels. The CAPI controller's CRD migrator still adds an annotation to them, and the CVO tolerates that. Only the provider-installer's apply and its patch loop break them.

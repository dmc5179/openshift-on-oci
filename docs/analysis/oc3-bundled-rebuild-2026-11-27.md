# OC3 bundled rebuild: install, autoscaler, upgrade (2026-11-26/27)

One rebuild of the OC3 test cluster combining several tests that had been run one at a time: a fresh disconnected FIPS install with a dedicated etcd volume, Oracle's autoscaler with the fixes from earlier runs, and an upgrade from the mirror. Earlier results: [`oc3-fips-install-results.md`](oc3-fips-install-results.md), [`oc3-autoscaler-test-results.md`](oc3-autoscaler-test-results.md), [`oc3-autoscaler-fixes-2026-11-26.md`](oc3-autoscaler-fixes-2026-11-26.md).

**Code:** a local test branch = upstream `oracle-quickstart/oci-openshift` v1.6.2 + our PRs #92-#100 and #102 + the fork's autoscaler air-gap commits + the fixes below. Not pushed.
**Cluster:** Agent-based, `platform: external`, FIPS, mirror registry with `NeverContactSource`, 3 control plane + 3 compute VM.Standard.E5.Flex.

## Results

| Phase | Result |
|---|---|
| 1. Teardown of the previous cluster | 68 resources destroyed, nothing network-side (bring-your-own network). The image registry PVC was deleted first so its block volume didn't get orphaned. |
| 2. Mirror | Not needed. Installed 4.22.18 and upgraded to 4.22.22, both already mirrored (direct, unconditional edge in stable-4.22). |
| 3. Install 4.22.18 with an etcd volume | **Worked on the second attempt.** See findings 1-3. |
| Post-install | Installer IDMS patched to `NeverContactSource` (OCPBUGS-140771 again), oc-mirror IDMS/ITMS/catalog/signatures applied, default catalogs disabled (finding 5). 32/32 registries blocked on every node. |
| 4. Autoscaler | Air-gapped install worked. Scale 0 → 1 → 0 worked twice (node Ready at 364 s and 424 s; instance terminated after about 18 min). The autoscaled node: FIPS, 32/32 blocked, no chrony pool, every pull from the mirror. The network configuration fix shared privately with Oracle held. **The IPAM CRD fix did not hold** (finding 4). |
| 5. Upgrade 4.22.18 → 4.22.22 | **Worked.** `oc adm upgrade --to-image` by mirror digest, signature verified from the mirrored ConfigMap. 62 minutes. All operators on 4.22.22, nothing degraded. FIPS, registry blocks, IDMS policy and catalog settings kept. Every image pulled from the mirror (CRI-O contacted no public registry). |

## Findings

1. **Install disk selection.** With a 100 GB volume attached to each control plane VM before discovery, the Agent-based Installer chose it as the installation disk. The inventory reports the OCI boot volume as not bootable, so the smallest disk wins. We fixed it per host through the assisted-service API (`disks_selected_config`) before the install started. `rootDeviceHints` aren't an option because they need per-host MACs, which OCI assigns at launch.
2. **`/dev/sdb` isn't stable.** Our first day-1 MachineConfig used `device: /dev/sdb` with `wipe_table: true` (from an old example; current Red Hat docs don't use `/dev/sdb`). On one control plane node the disks enumerated the other way after the install reboot, and Ignition wiped and reformatted the OS disk. Bootstrap then timed out. Fix: `/dev/disk/by-path/pci-0000:18:00.0-scsi-0:0:1:1` (first paravirtualized block volume on this shape; the boot volume is `...0:0:0:1`). On the second install a different node enumerated the other way, and on the upgrade reboot it swapped again. Both times `/var/lib/etcd` stayed on the right volume.
3. **PR #95 two-pass gap.** The boot-artifacts module only existed once a file path was set, but the ISO needs the PAR URL before the files exist. Fixed in PR #95 (`use_object_storage_boot_artifacts`, creates the PARs on the first apply). v1.6.2's new webserver module also runs on every disconnected install. The same variable turns it off.
4. **The Oracle autoscaler operator re-applies OpenShift's IPAM CRDs on every start.** Its `crdgen` init container applies 27 CRDs, including `ipaddressclaims`/`ipaddresses.ipam.cluster.x-k8s.io`, which OpenShift ships through the cluster-version operator. ClusterVersion goes `Failing`. The installer Job changes from 11-26 are needed but not enough. The 11-26 "fixed" result only re-ran the Job and never restarted the operator. Removing the autoscaler and letting the CVO recreate the CRDs clears it in about 3 minutes. Red Hat hit the same class of conflict with HyperShift (OCPBUGS-123791).
5. **OLM v1 default catalogs.** `disableAllDefaultSources` removes only the OLM v0 CatalogSources. The three default ClusterCatalogs kept trying registry.redhat.io until set to `availabilityMode: Unavailable` (OSDOCS-24188 tracks the docs for 5.0).
6. **Terraform drift.** Every plan after install wants to replace all instances (boot volumes created at 10 VPUs/GB regardless of the request) and strip tenancy tag defaults from LBs, IAM and DNS. Needs `ignore_changes`.
7. **Smaller items.**
   - A one-time burst of 1,377 rejected router pods (`NodePorts`) on one worker while it joined. It stopped after 10 minutes.
   - The installer host can't reach the agent API on port 8090 in our peered-VCN setup, so `agent wait-for` saw nothing. A network created by the stack allows all traffic from inside the VCN, so this is specific to our setup.
   - The CVO reaches the public update service in this simulated-disconnected environment. The upgrade didn't rely on it.

## Follow-ups (2026-11-27)

- Finding 1: filed OCPBUGS-148283 (the agent only treats "DOS/MBR boot sector" as bootable, so an ISO-based boot volume loses to a smaller data disk).
- Finding 4: input on OCPSTRAT-1322 (partner Cluster API on `platform: external`, see also OCPSTRAT-3724) and a correction on oracle-quickstart/oci-openshift #103.
- Findings 1-2 (etcd disk): input on OCPSTRAT-2546 (additional disks at install time).
- Finding 5: comment on OSDOCS-24188 asking for 4.22 coverage.
- Finding 6: oracle-quickstart/oci-openshift #104, with a patch.
- Finding 3: PR #95 updated. PRs #93, #94 and #97 brought up to v1.6.2.
- Summary on OCPSTRAT-3871.

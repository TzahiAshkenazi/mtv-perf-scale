# Pure FlashArray CSI — Portworx PX-CSI + offload (any OCP cloud)

SC for Pure offload TCs **13.x**: `pure-perf-iscsi`

Folder: `config/csi_drivers_deploy/pure/`

Pure’s OpenShift CSI path for MTV XCOPY is **Portworx PX-CSI** (provisioner `pxd.portworx.com`, backend `pure_block`) — not the frozen PSO Helm chart.

---

## Which flow?

| Situation | Flow |
|-----------|------|
| **New cluster** — no Portworx/PX-CSI yet | **Full install** (A → B → C → D below) |
| **PX-CSI already running** — fix Pure secrets / SC / offload | **Short fix** |

### Short fix (operator + StorageCluster already up)

```bash
cd config/csi_drivers_deploy/pure

# Needs STORAGE_PURE_MGMT_IP + STORAGE_PURE_API_TOKEN in BWS (or exported)
bws run -- ./create-pure-secrets.sh
oc apply -f 05-storageclass_pure-perf-iscsi.yaml
oc get sc pure-perf-iscsi
# then re-run TC 13.0
```

---

## cloud15 values (verified from BWS)

| Item | Value |
|------|--------|
| Mgmt FQDN | `mgmt-pure-x70r5.rdu2.scalelab.redhat.com` (`STORAGE_PURE_MGMT_IP`) |
| Mgmt IP | `10.1.41.80` (resolves; TCP 443 + 22 open) |
| User | `pureuser` (`STORAGE_PURE_USER`) |
| Password | BWS `STORAGE_PURE_PW` (set — never commit) |
| API token | BWS `STORAGE_PURE_API_TOKEN` (FA user `mtv-offload-perf`) |
| SVM | N/A (Pure has no SVM) |
| SC | `pure-perf-iscsi` |
| MTV secret | `pure` in `openshift-mtv` |
| StorageVendorProduct | `pureFlashArray` |

**MgmtEndPoint / STORAGE_HOSTNAME = host or FQDN only — do not include `https://`** (Portworx and the script strip/add scheme as needed).

Same pattern as IBM (`10.1.41.183` / `superuser`) and ASA (`10.1.40.98` / `admin` / `svm_cloud15`).

---

## IMPORTANT — NICs / `PURE_ISCSI_ALLOWED_IFACES` (unlike IBM & NetApp)

| Field in `04` | cloud15 | Notes |
|---------------|---------|--------|
| `dataInterface` | `ens2f1np1.515` | Primary Pure storage NIC (worker VLAN); already set in `04` |
| `mgmtInterface` | `br-ex` | Leave as-is |
| `PURE_ISCSI_ALLOWED_IFACES` | **omitted** | Optional multipath pin. If set, names must exist in `iscsiadm -m iface`. Workers only have `default` → **CrashLoop**. Leave out unless you add iface MachineConfig. |

Worker VLANs (NMState — already present; **not** on the Pure array):

| Interface | VLAN | Subnet |
|-----------|------|--------|
| `ens2f1np1.515` | 515 | `172.20.115.0/24` |
| `ens2f0np0.615` | 615 | `172.21.115.0/24` |

Other clouds: edit `dataInterface` in `04` to that cloud’s Pure VLAN (`5NN`). Do not stack all clouds into one StorageCluster.

---

## Files

| # | File | Apply? |
|---|------|--------|
| 00 | `00-namespace.yaml` | yes |
| 01 | `01-operatorgroup.yaml` | yes — OwnNamespace in `portworx` |
| 02 | `02-subscription_portworx-operator.yaml` | yes |
| 03 | `03-px-pure-secret.yaml` | **NO** — placeholder; use script |
| — | `create-pure-secrets.sh` | **yes** via `bws run` (CSI always; MTV when prefix available) |
| 04 | `04-StorageCluster_px-csi.yaml` | yes — after CSI secret; edit `dataInterface` per cloud |
| 05 | `05-storageclass_pure-perf-iscsi.yaml` | yes — `copy-offload: "true"` |

---

## Full install (new cluster)

```bash
cd config/csi_drivers_deploy/pure

# A) Operator
oc apply -f 00-namespace.yaml
oc apply -f 01-operatorgroup.yaml
oc apply -f 02-subscription_portworx-operator.yaml
oc get csv -n portworx -w          # Succeeded

# B) CSI secret only (ALWAYS via BWS — never oc apply 03 with REPLACE_)
#    MTV secret is skipped until StorageCluster has clusterUid (see D).
chmod +x create-pure-secrets.sh
bws run -- ./create-pure-secrets.sh

# C) StorageCluster + SC (edit dataInterface in 04 for non-cloud15)
oc apply -f 04-StorageCluster_px-csi.yaml
oc get storagecluster -n portworx -w   # wait Ready + clusterUid
oc get pods -n portworx -w             # PX-CSI pods Running

oc apply -f 05-storageclass_pure-perf-iscsi.yaml
oc get sc pure-perf-iscsi

# D) MTV secret (needs PURE_CLUSTER_PREFIX from StorageCluster UID)
bws run -- ./create-pure-secrets.sh
# refreshes CSI secret + creates openshift-mtv/pure with prefix
```

### Verify before offload TC 13.x

```bash
oc get storagecluster -n portworx
oc get secret px-pure-secret -n portworx
oc get secret pure -n openshift-mtv -o go-template='{{range $k,$v := .data}}{{$k}}={{len $v}}{{"\n"}}{{end}}'
# STORAGE_HOSTNAME / STORAGE_TOKEN / PXD_STORAGE_CLASS / PURE_CLUSTER_PREFIX non-zero

# Optional smoke PVC
oc apply -f - <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pure-smoke
  namespace: default
spec:
  accessModes: [ReadWriteOnce]
  volumeMode: Block
  resources:
    requests:
      storage: 1Gi
  storageClassName: pure-perf-iscsi
EOF
oc get pvc pure-smoke -n default -w
```

Then run TC `1vm-pure-1tb-offload-cold-tc13-0` (StorageMap → SC `pure-perf-iscsi`, secret `pure`, product **Pure FlashArray**).

---

## MTV StorageMap offload (checklist)

- Destination SC: `pure-perf-iscsi`
- Offload plugin: vSphere XCOPY
- Storage secret: `pure` (`openshift-mtv`)
- Storage product: **Pure Storage FlashArray** / `pureFlashArray`
- Source DS + target must be the **same** FlashArray

`PURE_CLUSTER_PREFIX` / `PXD_STORAGE_CLASS` are set automatically by `create-pure-secrets.sh` after StorageCluster is up. Manual override:

```bash
PURE_CLUSTER_PREFIX="px_$(oc get storagecluster -n portworx -o jsonpath='{.items[0].status.clusterUid}' | cut -c1-8)" \
  bws run -- ./create-pure-secrets.sh
```

---

## Lessons / notes

1. **`oc apply -f 03`** with placeholders → PX-CSI cannot talk to the array.
2. BWS: mgmt + user/pw + **`STORAGE_PURE_API_TOKEN`** (FA user `mtv-offload-perf`). Export the token if missing from BWS before `bws run`.
3. **New cluster:** run the secrets script **twice** — once before `04` (CSI), once after StorageCluster Ready (MTV + prefix).
4. Worker **iSCSI + multipath** must already work (same lab prep as IBM/NetApp).
5. Do not install Portworx into `openshift-operators` — keep ns `portworx`.
6. Older **PSO Helm `pure-csi`** is feature-frozen; use **PX-CSI** for this kit.

# NetApp ASA Trident — install + offload (any OCP cloud)

SC for ASA offload TCs **12.x**: `netapp-asa-perf-iscsi`

Folder: `config/csi_drivers_deploy/netapp/`

---

## Which flow?

| Situation | Flow |
|-----------|------|
| **New cluster** — no Trident yet | **Full install** (A → B → C below) |
| **Trident already running** — fix ASA secrets / TBC / offload | **Short fix** (only this) |

### Short fix (Trident already installed — cloud15 now)

```bash
cd config/csi_drivers_deploy/netapp

bws run -- ./create-asa-secrets.sh
oc apply -f 05-TridentBackendConfig_tbc-asa-perf.yaml
oc get tbc -n trident -o wide    # must be Bound / Success

# then re-run TC 12.0
```

Skip `00`–`03` and `06` if pods + SC already exist.

---

## cloud15 values (working)

| Item | Value |
|------|--------|
| System Manager (HTTPS only) | `10.1.40.88` — SSH often fails here |
| Trident / MTV mgmt IP | `10.1.40.98` (`STORAGE_NETAPP_ASA_MGMT_IP`) |
| SVM | `svm_cloud15` |
| TBC | `tbc-asa-perf` |
| SC | `netapp-asa-perf-iscsi` |
| BWS | `STORAGE_NETAPP_ASA_MGMT_IP` / `_USER` / `_PW` |

---

## Files

| # | File | Apply? |
|---|------|--------|
| 00 | `00-namespace.yaml` | yes |
| 01 | `01-operatorgroup.yaml` | yes — AllNamespaces in `trident` (**never** `openshift-operators`) |
| 02 | `02-subscription_trident-operator.yaml` | yes |
| 03 | `03-TridentOrchestrator.yaml` | yes |
| 04 | `04-netapp-backend-secret.yaml` | **NO** — placeholder only; use script |
| — | `create-asa-secrets.sh` | **yes** via `bws run` (CSI + MTV secrets) |
| 05 | `05-TridentBackendConfig_tbc-asa-perf.yaml` | yes — after secrets |
| 06 | `06-storageclass_netapp-asa-perf-iscsi.yaml` | yes |

---

## Full install (new cluster only)

```bash
cd config/csi_drivers_deploy/netapp

# A) Operator + CSI (once per cluster)
oc apply -f 00-namespace.yaml
oc apply -f 01-operatorgroup.yaml
oc apply -f 02-subscription_trident-operator.yaml
oc get csv -n trident -w          # Succeeded; only 1 trident CSV cluster-wide
oc apply -f 03-TridentOrchestrator.yaml
oc get pods -n trident            # controller + nodes Running

# B) Secrets (ALWAYS via BWS script — never oc apply 04)
chmod +x create-asa-secrets.sh
bws run -- ./create-asa-secrets.sh

# C) Backend + SC
oc apply -f 05-TridentBackendConfig_tbc-asa-perf.yaml
oc apply -f 06-storageclass_netapp-asa-perf-iscsi.yaml

oc get tbc -n trident -o wide     # must be Bound / Success
```

If Trident is already up, use **Short fix** at the top instead of Full install.

### Verify before offload TC 12.x

```bash
oc get tbc -n trident -o wide
# PHASE=Bound STATUS=Success

oc get secret ontap -n openshift-mtv -o go-template='{{range $k,$v := .data}}{{$k}}={{len $v}}{{"\n"}}{{end}}'
# STORAGE_HOSTNAME / USER / PASSWORD / ONTAP_SVM all non-zero
# (HOSTNAME len ~16 for 10.1.40.98)
```

Then run TC `1vm-asa-1tb-offload-cold-tc12-0`.

---

## Lessons learned (why offload failed)

1. **`oc apply -f 04`** with `REPLACE_WITH_…` → TBC **401** → PVCs Pending → populate `FailedScheduling` / unbound PVC.
2. **MTV `ontap` secret** still on old AFF (`10.1.41.137` / `iscsi1`) while SC is ASA → offload talks to wrong array. Must be `10.1.40.98` + `svm_cloud15`.
3. **`bws run -- oc create … --dry-run -o json | oc apply`** breaks when password has special chars (`yaml: mapping values…`). Use **`create-asa-secrets.sh`** (direct `oc create`, no JSON pipe).
4. Trident Subscription must stay in ns **`trident`**, not `openshift-operators` (CSV flood).

---

## Other clouds

Edit before apply:
- `05`: `managementLIF` + `svm: svm_<CLOUD>`
- `create-asa-secrets.sh`: `ONTAP_SVM=svm_<CLOUD>` (or `export ONTAP_SVM=…` before `bws run`)

```bash
ONTAP_SVM=svm_cloudXX bws run -- ./create-asa-secrets.sh
```

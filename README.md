# Multi-Cluster Disaster Recovery with OpenShift GitOps & ACM

This repository manages multi-cluster disaster recovery (DR) deployments across three OpenShift clusters orchestrated by **Red Hat Advanced Cluster Management (RHACM)** and **OpenShift GitOps (Argo CD)** using **Dell PowerMax (MetroSync)** for synchronous replication and **VolSync / SRDF-A** for asynchronous regional replication.

---

## Architecture Overview

* **Cluster A (`cluster-a`):** Primary data center (Active during normal operations).
* **Cluster B (`cluster-b`):** Metro secondary data center (Synchronous replication with Cluster A via Dell PowerMax SRDF/Metro, RPO = 0).
* **Cluster C (`cluster-c`):** Remote regional site (Asynchronous replication via VolSync / SRDF-A).
* **RHACM Hub Cluster:** Multi-cluster control plane managing cluster placement decisions and Argo CD ApplicationSets.

---

## Directory Structure

```text
dr-gitops/
├── base/
│   ├── kustomization.yaml
│   ├── placement.yaml
│   └── applicationset.yaml
└── overlays/
    ├── site-a-primary/
    │   ├── kustomization.yaml
    │   └── patch-placement.yaml
    ├── site-b-metro/
    │   ├── kustomization.yaml
    │   └── patch-placement.yaml
    └── site-c-regional/
        ├── kustomization.yaml
        └── patch-placement.yaml
```

---

## Prerequisites

1. Authenticate to the **RHACM Hub cluster** with `cluster-admin` privileges:
   ```bash
   oc login https://api.hub-cluster.example.com:6443
   ```
2. Ensure the managed clusters are labeled with their respective roles:
   ```bash
   oc label managedcluster cluster-a site-role=primary dr-group=production-apps --overwrite
   oc label managedcluster cluster-b site-role=secondary-metro dr-group=production-apps --overwrite
   oc label managedcluster cluster-c site-role=regional-dr dr-group=production-apps --overwrite
   ```

---

## Operational Runbooks

### Scenario 1: Normal Operations (Deploy to Primary Site A)

Under normal operating conditions, workloads run in Site A.

1. **Apply the primary overlay:**
   ```bash
   oc apply -k dr-gitops/overlays/site-a-primary/
   ```

2. **Verify Placement decision:**
   ```bash
   oc get placementdecision -n openshift-gitops -l cluster.open-cluster-management.io/placement=production-workload-placement -o yaml
   ```
   *Expected output: Cluster decisions show `cluster-a`.*

3. **Verify GitOps application deployment:**
   ```bash
   oc get applications -n openshift-gitops production-workload-cluster-a
   ```

---

### Scenario 2: Metro Disaster Recovery (Failover to Site B)

**Trigger:** Total outage of Site A (hardware, cooling, power).  
**Recovery Target:** Site B (Dell PowerMax SRDF/Metro, RPO = 0).

1. **Storage Pre-check / Fence Site A (Dell SAN):**
   Ensure storage replication is split or write-disabled on Site A to prevent split-brain access.

2. **Shift ACM Placement to Site B:**
   ```bash
   oc apply -k dr-gitops/overlays/site-b-metro/
   ```

3. **Verify Placement re-evaluation:**
   ```bash
   oc get placementdecision -n openshift-gitops -l cluster.open-cluster-management.io/placement=production-workload-placement -o jsonpath='{.items[*].status.decisions[*].clusterName}'
   ```
   *Expected output: `cluster-b`.*

4. **Monitor Application rollout on Cluster B:**
   ```bash
   oc get application -n openshift-gitops production-workload-cluster-b -w
   ```

5. **Redirect ingress / DNS / Load Balancers:**
   Update your global traffic manager (e.g., F5 BIG-IP, AWS Route53, Infoblox) to route user ingress traffic to Cluster B's router VIP.

---

### Scenario 3: Regional Disaster Recovery (Failover to Site C)

**Trigger:** Catastrophic metropolitan-wide event impacting both Site A and Site B.  
**Recovery Target:** Remote Site C (VolSync / Asynchronous Replication, RPO = snapshot delta).

1. **Shift ACM Placement to Site C:**
   ```bash
   oc apply -k dr-gitops/overlays/site-c-regional/
   ```

2. **Verify Placement decision:**
   ```bash
   oc get placementdecision -n openshift-gitops -l cluster.open-cluster-management.io/placement=production-workload-placement -o jsonpath='{.items[*].status.decisions[*].clusterName}'
   ```
   *Expected output: `cluster-c`.*

3. **Monitor volume restoration and pod launch on Cluster C:**
   ```bash
   # Check VolSync destination restoration status (on Cluster C)
   oc get replicationdestination -n production-app
   
   # Check pod status (on Cluster C)
   oc get pods -n production-app -w
   ```

4. **Redirect ingress / DNS:**
   Update global DNS/load balancers to route external traffic to Cluster C.

---

### Scenario 4: Failback Operations (Restoring Site A)

Once primary Site A infrastructure has recovered and SAN replication has resynchronized:

1. **Synchronize storage replication:**
   Ensure Dell PowerMax SRDF/Metro has fully resynchronized from Site B back to Site A.

2. **Revert Placement back to Site A:**
   ```bash
   oc apply -k dr-gitops/overlays/site-a-primary/
   ```

3. **Validate workloads return to Cluster A:**
   ```bash
   oc get application -n openshift-gitops production-workload-cluster-a -w
   ```

4. **Switch ingress traffic:**
   Redirect production DNS/traffic back to Cluster A.

---

## Automation Integration (Ansible)

To avoid manual CLI intervention during disaster recovery events, these `oc apply -k` commands can be triggered via Ansible Automation Platform:

```yaml
- name: Failover to Secondary Metro Cluster
  kubernetes.core.k8s:
    state: present
    definition: "{{ lookup('kubernetes.core.kustomize', dir='dr-gitops/overlays/site-b-metro') }}"
```

---

## Sources

- [Red Hat OpenShift Virtualization disaster recovery guide](https://access.redhat.com/articles/7041594)
- [Deploying Hosted Control Plane Clusters with Zero Touch Provisioning](https://access.redhat.com/articles/7133715)
- [VolSync persistent volume replication service](https://docs.redhat.com/en/documentation/red_hat_advanced_cluster_management_for_kubernetes/5.0/html/volsync/volsync)

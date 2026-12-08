# Longhorn on k3s

- https://longhorn.io/docs/
- Cluster: k3s HA on Vagrant (`1.Introduction and setup/k3s`), context `k3s-ha`
- Longhorn version installed: v1.13.0 (Helm chart `longhorn/longhorn`)

## 1. What is Longhorn?

- Longhorn is **not another machine**. It is distributed block storage that runs **as pods inside the cluster**, on the same nodes.
- It uses each node's local disk (`/var/lib/longhorn`) and turns it into **replicated volumes** for PVCs.
- If a node dies, the data still exists on other nodes → the pod can move to another node and keep its data.

| Storage | Where data lives |
|---|---|
| `local-path` (k3s default) | One node's disk only. Node dies → data unavailable, pod stuck `Pending`. |
| **Longhorn** | Replicated across the cluster's own nodes. No extra hardware. |
| NFS / SAN | A separate storage machine outside the cluster |
| Ceph (Rook) | Like Longhorn (in-cluster), heavier and more powerful |
| AWS EBS / OpenStack Cinder | The cloud provider's storage service |

## 2. How it works

```
k3s-worker-1                 k3s-worker-2                 k3s-worker-3
 app pod
  └─ /data (PVC)
      │ ext4
      ▼
 /dev/longhorn/pvc-xxx  (iSCSI)
      │
 ENGINE ──────TCP──────────► replica (.img)   ──TCP──────► replica (.img)
 /var/lib/longhorn          /var/lib/longhorn            /var/lib/longhorn
```

1. **Create**: PVC (`storageClassName: longhorn`) → CSI provisioner → Longhorn `Volume` CRD → manager picks nodes for replicas → each replica is a sparse file in `/var/lib/longhorn/replicas/`.
2. **Attach**: pod scheduled on a node → an **engine** process starts on that node → it exposes the volume as a local block device via **iSCSI** → formatted (ext4) and mounted into the pod.
3. **Write**: every write goes through the engine and is copied **synchronously to all replicas**. The write only completes when all healthy replicas confirm.
4. **Read**: served from one healthy replica (local one if data locality is enabled).
5. **Replica node fails**: volume becomes `Degraded`, app keeps running, Longhorn **rebuilds** a new replica on another node from a healthy copy.
6. **Pod's node fails**: pod rescheduled → volume attached on the new node → new engine connects to the surviving replicas.
7. **Snapshot**: copy-on-write chain of `.img` files (instant). **Backup**: copy to S3/NFS outside the cluster.

Three key pieces:
- **longhorn-manager** (one per node): the brain, schedules replicas and rebuilds.
- **Engine** (one per volume, on the pod's node): receives I/O and copies writes to replicas.
- **Replica** (2–3 per volume, on different nodes): stores the data.

## 3. Prerequisites on every node

- `open-iscsi` with `iscsid` running (engine exposes volumes via iSCSI)
- `nfs-common` (for ReadWriteMany volumes)
- `iscsi_tcp` kernel module loaded
- `multipathd` must not grab Longhorn devices
- Resources: Longhorn recommends ~4 vCPU / 4 GB per node. Workers with 1 GB RAM are too small (pods get OOM-killed).

Installed with Ansible: `1.Introduction and setup/k3s/ansible/longhorn-prereqs.yml`

```bash
cd "1.Introduction and setup/k3s/ansible"
ansible-playbook longhorn-prereqs.yml
```

Check all nodes:
```bash
ansible k3s_cluster -b -m shell -a 'systemctl is-active iscsid; lsmod | grep iscsi_tcp'
```

## 4. Install

Run on the **laptop** (any folder). Helm/kubectl talk to the k3s API server `https://192.168.56.11:6443` via `~/.kube/config`.

```bash
kubectl config use-context k3s-ha
helm repo add longhorn https://charts.longhorn.io && helm repo update
helm install longhorn longhorn/longhorn -n longhorn-system --create-namespace --set defaultSettings.defaultReplicaCount=2 --set persistence.defaultClassReplicaCount=2
kubectl get pods -n longhorn-system -w
```

| Part | Meaning |
|---|---|
| `kubectl config use-context k3s-ha` | Send all kubectl/helm commands to the k3s cluster |
| `helm repo add` / `update` | Register the chart repo and download its index (laptop only) |
| `helm install longhorn longhorn/longhorn` | Release name `longhorn`, chart `<repo>/<chart>` |
| `-n longhorn-system --create-namespace` | Install into that namespace, create it if missing |
| `defaultSettings.defaultReplicaCount=2` | New volumes get 2 copies on 2 nodes (default 3) |
| `persistence.defaultClassReplicaCount=2` | Same, for the `longhorn` StorageClass |
| `kubectl get pods -w` | Watch pods start, Ctrl+C to stop watching |

Make `longhorn` the only default StorageClass (k3s `local-path` is also default):
```bash
kubectl patch storageclass local-path -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"false"}}}'
kubectl get storageclass
```

UI:
```bash
kubectl port-forward -n longhorn-system svc/longhorn-frontend 8081:80
# http://localhost:8081
```

## 5. Why 30 pods?

Longhorn is ~10 components. Most run **once per node** or **3 copies for HA**. With 3 storage nodes (workers):

| Pods | Component | Type | Why |
|---|---|---|---|
| 3 | `longhorn-manager` | DaemonSet | One per node: creates replicas/engines, watches the node's disks |
| 3 | `longhorn-global-manager` | Deployment | Manager in global mode (`longhorn-manager -d global`), cluster-wide tasks |
| 3 | `instance-manager` | Longhorn CRD | One per node: runs the engine and replica processes |
| 3 | `engine-image-ei-…` | DaemonSet | One per node: puts the engine binary on each node (live upgrades) |
| 3 | `longhorn-csi-plugin` | DaemonSet | One per node: mounts volumes into pods (node part of CSI) |
| 3 | `csi-provisioner` | Deployment | New PVC → create volume |
| 3 | `csi-attacher` | Deployment | Attach volume to the pod's node |
| 3 | `csi-resizer` | Deployment | Grow a PVC |
| 3 | `csi-snapshotter` | Deployment | `VolumeSnapshot` support |
| 2 | `longhorn-ui` | Deployment | Web dashboard |
| 1 | `longhorn-driver-deployer` | Deployment | Registers the CSI driver |
| **30** | | | |

- Per-node components: 4 × 3 = 12 (more nodes → more pods)
- CSI sidecars: 4 × 3 = 12, but only **one is active** (leader election), the other two are standby
- Masters are not used: they have the taint `node-role.kubernetes.io/master`

Lighter setup for small VMs (1 copy of each CSI sidecar and UI, −9 pods):
```bash
helm upgrade longhorn longhorn/longhorn -n longhorn-system --reuse-values --set csi.attacherReplicaCount=1 --set csi.provisionerReplicaCount=1 --set csi.resizerReplicaCount=1 --set csi.snapshotterReplicaCount=1 --set longhornUI.replicas=1
```

Where things run:
```bash
kubectl get pods -n longhorn-system -o wide          # pod IP + node
kubectl get svc -n longhorn-system                   # ClusterIPs (UI, backend, webhook)
kubectl get nodes.longhorn.io -n longhorn-system     # storage nodes, schedulable?
kubectl get volumes.longhorn.io -n longhorn-system   # volumes + health
kubectl get replicas.longhorn.io -n longhorn-system -o custom-columns=NAME:.metadata.name,NODE:.spec.nodeID,STATE:.status.currentState
```

## 6. Test

### Step 1: PVC + Deployment that writes to it
```bash
kubectl create namespace lh-test
kubectl apply -n lh-test -f - <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data
spec:
  accessModes: [ReadWriteOnce]
  storageClassName: longhorn
  resources:
    requests:
      storage: 1Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: writer
spec:
  replicas: 1
  selector: {matchLabels: {app: writer}}
  template:
    metadata: {labels: {app: writer}}
    spec:
      containers:
      - name: writer
        image: busybox:1.36
        command: ["sh", "-c", "while true; do date >> /data/log.txt; sleep 5; done"]
        volumeMounts:
        - {name: data, mountPath: /data}
      volumes:
      - name: data
        persistentVolumeClaim: {claimName: data}
EOF
```

### Step 2: Check
```bash
kubectl get pvc,pod -n lh-test -o wide                 # PVC Bound, pod Running
kubectl get volumes.longhorn.io -n longhorn-system     # attached, healthy
kubectl exec -n lh-test deploy/writer -- tail -3 /data/log.txt
```
*Expect:* 2 replicas on 2 different workers, a new timestamp every 5 seconds.

### Step 3: Data survives pod restart
```bash
kubectl delete pod -n lh-test -l app=writer
kubectl exec -n lh-test deploy/writer -- head -3 /data/log.txt
```
*Expect:* old timestamps are still there.

### Step 4: Node failover
```bash
kubectl get pod -n lh-test -o wide                    # note the node, e.g. k3s-worker-1
kubectl drain k3s-worker-1 --ignore-daemonsets --delete-emptydir-data
kubectl get pod -n lh-test -o wide -w                 # pod moves to another worker
kubectl exec -n lh-test deploy/writer -- head -3 /data/log.txt
kubectl uncordon k3s-worker-1
```
*Expect:* pod runs on another node with the same data. With `local-path` it would be stuck `Pending`.

### Step 5: Replica rebuild (optional)
```bash
cd "1.Introduction and setup/k3s"
vagrant halt k3s-worker-3                              # a node with a replica, not the pod
kubectl get volumes.longhorn.io -n longhorn-system -w  # degraded, app keeps writing
vagrant up k3s-worker-3                                # replica rebuilds → healthy
```

### Clean up
```bash
kubectl delete namespace lh-test
```
StorageClass `reclaimPolicy: Delete` → Longhorn deletes the volume and replicas too.

## 7. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `ImagePullBackOff`, `lookup auth.docker.io: Try again` | Temporary DNS failure in the VM. Retries by itself, or `kubectl delete pod -n longhorn-system --field-selector=status.phase=Pending` |
| Pods `OOMKilled` / restarting | Nodes too small. Give workers 2 GB RAM, or use the lighter setup above |
| PVC `Pending`, volume won't attach | `open-iscsi` missing or `iscsid` not running on the node → run the prereqs playbook |
| Two `(default)` StorageClasses | Patch `local-path` to non-default (section 4) |
| `kubectl` fails when `k3s-master-1` is down | kubeconfig points only at `192.168.56.11`. Use `.12`/`.13`, or put a load balancer / kube-vip in front of the 3 API servers |

## 8. Test results (8 Dec 2026)

Full run with every command, real output and UI screenshots:
- Local page: [longhorn-test/index.html](longhorn-test/index.html) (open in a browser: `xdg-open "10. K8s storage/longhorn-test/index.html"`)
- Online copy (private artifact): https://claude.ai/artifact/J1xkSVHVScDpzAQKbWpQbc

| Step | Result |
|---|---|
| Create PVC + writer | Healthy, 2 replicas on worker-1 and worker-2, pod on worker-3 |
| Delete pod | Data kept |
| Drain worker-3 | Blocked by bare pod `default/storage-demo-pod` (no `--force` used) |
| Move pod off worker-3 | Started on worker-1 with all data, ~27 s downtime |
| Power off worker-2 | Volume degraded, app kept writing |
| Power on worker-2 | Replica rebuilt in ~20 s, healthy, 79 log lines, none lost |

Healthy volume, replicas on worker-1 and worker-2:

![Healthy volume](longhorn-test/img/ui-volume-detail.png)

worker-2 powered off, volume degraded, replica failed:

![Degraded volume](longhorn-test/img/ui-degraded-volume-detail.png)

![Node down](longhorn-test/img/ui-degraded-node.png)

After recovery:

![Dashboard healthy](longhorn-test/img/ui-dashboard.png)

# Full setup: JupyterHub with ml-workspace on a new cluster

From empty servers to a running team JupyterHub, and how to operate it afterwards. Nothing in the
JupyterHub configuration is tied to one cluster: you set a handful of values in
[`jupyterhub/config.env`](jupyterhub/config.env) and [`jupyterhub/deploy.sh`](jupyterhub/deploy.sh)
works out the rest from the cluster (storage, which node the hub runs on, GPU nodes, namespace,
permissions).

**What you end up with:** developers sign up, an admin approves them and assigns CPU, RAM, GPUs,
image and storage on a **Users & Resources** page, and each developer gets their own workspace
(JupyterLab, a VNC desktop, VS Code, nested Docker) with exactly those resources.
[`jupyterhub/SETUP.md`](jupyterhub/SETUP.md) is the day-to-day guide for admins and developers.

## Contents

1. [What the servers need](#1-what-the-servers-need)
2. [Build and push the images](#2-build-and-push-the-images)
3. [Label the GPU nodes](#3-label-the-gpu-nodes)
4. [Check storage](#4-check-storage)
5. [Configure](#5-configure)
6. [Deploy](#6-deploy)
7. [First login](#7-first-login)
8. [Updating later](#8-updating-later)
9. [Checking a developer's CPU, RAM, GPUs and storage](#9-checking-a-developers-cpu-ram-gpus-and-storage)
10. [Finding a user's data on the servers](#10-finding-a-users-data-on-the-servers)
11. [Troubleshooting](#11-troubleshooting)
12. [Backup and uninstall](#12-backup-and-uninstall)

## 1. What the servers need

| | Requirement | Check |
|---|---|---|
| Kubernetes | 1.30 or newer, containerd runtime | `kubectl version`, `kubectl get nodes` |
| GPU nodes | NVIDIA driver, and the **NVIDIA Container Toolkit as containerd's default runtime** - the workspaces get their GPUs through it (no device plugin, no RuntimeClass) | on the node: `nvidia-smi`; `grep default_runtime_name /etc/containerd/config.toml` → `nvidia` |
| Storage | A StorageClass, ideally the cluster default. Network storage (NFS, Longhorn, Ceph) or node-local (local-path) both work - see [step 4](#4-check-storage) | `kubectl get storageclass` |
| DNS | Pods can resolve outside names (image pulls, pip, apt inside workspaces) | `kubectl run dnstest --rm -it --image=busybox:1.36 --restart=Never -- nslookup registry-1.docker.io` |
| Registry | Every node can pull from your image registry | on a node: `sudo crictl pull <image>` |
| Admin machine | `kubectl` with cluster-admin access, `helm` 3, `git` | `kubectl auth can-i '*' '*' -A` → `yes` |

Make the NVIDIA runtime containerd's default on each GPU node (once per node):

```bash
sudo nvidia-ctk runtime configure --runtime=containerd --set-as-default
sudo systemctl restart containerd
```

The hub doesn't talk to the internet beyond pulling its own images; workspaces need outbound access
for whatever developers install.

## 2. Build and push the images

Both images come from this repo - full instructions in [BUILD.md](BUILD.md). In short, on a build
machine with ~120 GB free disk:

```bash
REG=<your-registry>/ml-workspace
TAG=$(git rev-parse --short HEAD)
docker build -t $REG:$TAG .
docker build -t $REG:$TAG-gpu --build-arg ARG_WORKSPACE_BASE_IMAGE=$REG:$TAG \
  --build-arg ARG_WORKSPACE_FLAVOR=gpu --build-arg ARG_VCS_REF=$TAG gpu-flavor/
docker push $REG:$TAG && docker push $REG:$TAG-gpu
```

Both images then go into the `IMAGES` list in `config.env` (step 5).

## 3. Label the GPU nodes

The hub needs to know how many GPUs each node has. Automatically, for every node, with NVIDIA GPU
Feature Discovery (it only adds labels - it doesn't hand out GPUs or clash with other GPU tooling):

```bash
helm repo add nvdp https://nvidia.github.io/k8s-device-plugin && helm repo update
helm upgrade --install gfd nvdp/nvidia-device-plugin -n gpu-feature-discovery --create-namespace \
  --set devicePlugin.enabled=false --set gfd.enabled=true
kubectl get nodes -L nvidia.com/gpu.count,nvidia.com/gpu.product     # every GPU node shows a count
```

Or by hand, per node (this also overrides GFD's count):
`kubectl label node <node> ml-workspace/gpu-count=4`. Nodes without either label are treated as
CPU-only.

The Users & Resources page lists **every node** - control-plane (master) nodes too, marked
*(control-plane)*; cordoned and not-ready nodes are listed but marked, and servers can't start on
them until they're available. Assigning a master or a tainted node lets that user's server run there
(the hub adds the matching tolerations). To keep a node out of the list entirely:
`kubectl label node <node> ml-workspace/hidden=true`.

## 4. Check storage

```bash
kubectl get storageclass          # "(default)" marks the default; PROVISIONER shows the kind
```

- **Network storage** (e.g. `nfs-subdir-external-provisioner`, Longhorn, Ceph): nothing to do. Users
  can run on any node; volumes can grow if the class has `ALLOWVOLUMEEXPANSION: true`.
- **Node-local storage** (`rancher.io/local-path`): each volume lives on one node's disk, so the hub
  and every user stay on the node where their volume was created. local-path only creates volumes on
  the nodes listed in its config's `nodePathMap`:
  ```bash
  kubectl -n local-path-storage get configmap -o yaml | grep -A20 nodePathMap
  ```
  Either list every node you'll use there, add a `DEFAULT_PATH_FOR_NON_LISTED_NODES` entry (applies to
  all other nodes), or hide the unsupported nodes (step 3). Sizes on local-path aren't enforced and
  can't be grown.

`deploy.sh` uses the cluster's default class unless you set `STORAGE_CLASS`.

## 5. Configure

Edit [`jupyterhub/config.env`](jupyterhub/config.env) - the only file with installation-specific
values:

| Setting | Meaning | Example |
|---|---|---|
| `IMAGES` | The images admins can assign - one per line: `<name> <image> [gpu]`. Add as many as you like; `gpu` marks images with CUDA (only those can be given GPUs) | see below |
| `NAMESPACE`, `RELEASE` | Where the hub is installed | `jhub`, `jhub` |
| `CHART_VERSION` | Zero to JupyterHub chart; must stay **4.x** (JupyterHub 5, matching the image) | `4.4.3` |
| `NODE_PORT` | Port on every node's IP (30000-32767) | `30085` |
| `ADMIN_USER` | The first account to sign up with; becomes the admin | `admin` |
| `STORAGE_CLASS` | Optional - empty means the cluster default | |
| `HUB_NODE` | Optional - empty means automatic | |

```bash
IMAGES="
gpu        registry.example.com/ml-workspace:b36e5d8-gpu   gpu
cpu        registry.example.com/ml-workspace:b36e5d8
pytorch-2  registry.example.com/pytorch-workspace:2.6      gpu
"
```

The name is what admins pick on Users & Resources and what's saved in each user's assignment. To
roll out a new build, change the image behind a name (`gpu`, `cpu`) - keep the names, or users
assigned to a removed name can't start until they're reassigned. Any setting can be overridden for
one run without editing the file, e.g. `NODE_PORT=31000 ./jupyterhub/deploy.sh`.

## 6. Deploy

```bash
./jupyterhub/deploy.sh --dry-run     # shows what it detected and the values it would use; changes nothing
./jupyterhub/deploy.sh               # installs, or upgrades an existing install
```

What it does, every run (safe to repeat):

- checks the settings, that `kubectl` reaches the cluster, and (if `docker` is available) that the
  images exist;
- finds the GPU nodes from their labels and warns if there are none;
- picks the storage class (yours or the cluster default) and checks it exists;
- decides where the hub runs:
  - **existing install:** stays on the node holding its database volume - accounts, passwords and
    resource assignments are on that disk; the database keeps its original storage class;
  - **new install, node-local storage:** a Ready node where that storage class already has volumes
    (proof it works there), otherwise the first Ready worker, with a warning;
  - **network storage:** not pinned to any node;
- creates the namespace with the Pod Security level the workspaces need, and the hub's extra
  permissions ([`hub-node-reader.yaml`](jupyterhub/hub-node-reader.yaml));
- runs `helm upgrade --install` with [`values.yaml`](jupyterhub/values.yaml) plus the values it
  worked out, waits for the hub, and prints the URL.

## 7. First login

1. Open `http://<any-node-ip>:<NODE_PORT>/hub/signup` and sign up as `ADMIN_USER` - **before sharing
   the URL**; whoever registers that name first is the admin.
2. Open **Users & Resources** (`/hub/resources`) and assign yourself resources: node, GPUs, CPU, RAM,
   image, storage. Nobody - admins included - can start a server without an assignment.
3. Start your server from **Home** and check JupyterLab, the Desktop and VS Code open.
4. Developers sign up; you approve and assign them on the same page. See
   [jupyterhub/SETUP.md](jupyterhub/SETUP.md) for the admin and developer guides.

## 8. Updating later

| Change | What to do |
|---|---|
| New images | Build and push (step 2), change the image (tag) behind the names in `IMAGES`, or add a line, then run `deploy.sh`. Users stop and start their server to get the new image |
| Change to `values.yaml` or the hub code | `git pull`, run `deploy.sh` |
| New GPU node | Join it to the cluster with the NVIDIA runtime (step 1); GFD labels it - it then appears in the Node dropdown |
| Different port or admin name | Edit `config.env`, run `deploy.sh` |

Running servers keep their image and resources until they're restarted.

## 9. Checking a developer's CPU, RAM, GPUs and storage

One command, for any user:

```bash
./jupyterhub/user-info.sh <username>
```

It shows what the admin assigned, the running server's limits, what's actually enforced inside it
(CPU cores, memory used / limit, visible GPUs, disk usage of each volume), live usage if the cluster
has metrics-server, and every volume with where its data lives. `./jupyterhub/user-info.sh --all`
lists every user's volumes and all running servers.

The same, by hand (namespace `jhub` - use yours):

```bash
# Assignments for everyone (what the admin set)
kubectl -n jhub exec deploy/hub -- cat /srv/jupyterhub/user-resources.json

# All running servers: user, node, CPU, memory, GPUs
kubectl -n jhub get pods -l component=singleuser-server -o custom-columns='USER:.metadata.annotations.hub\.jupyter\.org/username,NODE:.spec.nodeName,CPU:.spec.containers[0].resources.limits.cpu,MEMORY:.spec.containers[0].resources.limits.memory,GPUS:.metadata.annotations.ml-workspace/gpus'

# Live usage (needs metrics-server)
kubectl -n jhub top pods -l component=singleuser-server

# What's left on a node
kubectl describe node <node> | sed -n '/Allocated resources:/,/Events:/p'

# Inside one server: the real limits (nproc/free/htop show the whole node, not the user's share)
kubectl -n jhub exec jupyter-<user> -- sh -c 'cat /sys/fs/cgroup/cpu.max /sys/fs/cgroup/memory.max; echo $NVIDIA_VISIBLE_DEVICES; df -h /home /workspace'
```

`cpu.max` reads `<quota> <period>`: `1600000 100000` = 16 cores. `memory.max` is in bytes. Server
pods are named `jupyter-<username>` (usernames with special characters are escaped).

## 10. Finding a user's data on the servers

Every user has a home volume `claim-<user>` (holding `/home/<user>`, `/workspace` and their nested
Docker data in `.docker-data`) plus any extra volumes `claim-<user>-<name>`.

```bash
./jupyterhub/user-info.sh <username>     # "DATA LOCATION" column
./jupyterhub/user-info.sh --all          # every user
```

Example output:

```
VOLUME              STATUS  CLASS              SIZE    DATA LOCATION
claim-alice         Bound   local-path         200Gi   node gpu-node-1, directory /opt/local-path-provisioner/pvc-1a2b_jhub_claim-alice
claim-alice-data    Bound   nfs-client         500Gi   NFS 10.0.0.22:/exports/jhub-claim-alice-data-pvc-3c4d  [mounted at /data]
```

By hand - volume → PersistentVolume → location; what to read depends on the storage type:

```bash
kubectl -n jhub get pvc                                         # find the user's volume and its VOLUME (PV name)
kubectl get pv <pv-name> -o yaml | grep -A3 -E 'hostPath:|local:|nfs:|csi:|nodeAffinity:'
```

| Storage | Where the data is | How to get to it |
|---|---|---|
| local-path / local | `spec.hostPath.path` or `spec.local.path`, on the node in `spec.nodeAffinity` | `ssh <node>`, then `sudo ls -la <path>`, `sudo du -sh <path>` |
| NFS | `spec.nfs.server` : `spec.nfs.path` | on the NFS server, or `sudo mount -t nfs <server>:<path> /mnt/x` |
| CSI (Longhorn, Ceph, cloud) | `spec.csi.driver` / `volumeHandle` | through that system's own UI/CLI, or from a pod that mounts the volume |

Copying data out without touching the node: `kubectl -n jhub cp jupyter-<user>:/home/<user>/<path> ./<path>`
(server must be running). Files keep the user's ownership on disk; use `sudo` on the node.

Deleting a user (JupyterHub Admin page) **keeps** their volumes. A volume is only deleted with
`kubectl -n jhub delete pvc <name>`, and with local-path or a `Delete` reclaim policy its data is
then gone - to keep data even then:
`kubectl patch pv <pv-name> -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'`.

## 11. Troubleshooting

Start with:

```bash
kubectl -n jhub get pods,pvc -o wide
kubectl -n jhub logs deploy/hub --tail=100              # hub errors and per-user resource decisions
kubectl -n jhub describe pod jupyter-<user> | tail -20  # why a server is Pending / failing
kubectl -n jhub logs jupyter-<user> --tail=100          # inside a workspace while it starts
kubectl get events -n jhub --sort-by=.lastTimestamp | tail -20
```

| Symptom | Cause | Fix |
|---|---|---|
| `deploy.sh`: "No STORAGE_CLASS ... no default StorageClass" | No default class | Set `STORAGE_CLASS`, or mark one default |
| `deploy.sh`: "HUB_NODE=... but the hub's database is on ..." | Moving the hub would leave its database behind | Leave `HUB_NODE` empty |
| Hub `Pending`, `hub-db-dir` `Pending`, "config doesn't contain node X" | local-path can't create volumes on that node | Set `HUB_NODE` to a node in local-path's `nodePathMap`, `kubectl -n jhub delete pvc hub-db-dir` (empty on a new install), run `deploy.sh` again |
| Hub `Terminating`, new hub `Pending` | Its node is NotReady | Fix the node; the hub returns by itself. Never move it off its database |
| "No resources are assigned to your account yet" | No assignment | Admin assigns on Users & Resources |
| "Your assigned image ... isn't configured" | Images not set | Run `deploy.sh` (it sets them from `config.env`) |
| User server `Pending`: "Insufficient cpu/memory" | Node's CPU/RAM already reserved | Lower assignments or assign another node (step 9 shows what's used) |
| User server `Pending`: volume node affinity conflict | Node-local volume on another node than assigned | Assign the node shown by `user-info.sh` |
| `nvidia-smi: command not found` with GPUs assigned | NVIDIA runtime isn't containerd's default on that node | Step 1 on that node |
| `docker pull` in a workspace: "server misbehaving" / "connection refused" on the cluster DNS IP | CoreDNS broken or its upstream unreachable from pods | `kubectl -n kube-system logs -l k8s-app=kube-dns`; the Corefile must listen on `.:53` and forward to a DNS server reachable from pods |
| `ImagePullBackOff` on a user server | Node can't pull from the registry | `sudo crictl pull <image>` on that node; registry login/credentials on the nodes |
| `CUDA out of memory` on a shared GPU | Users on the same GPU share its memory | Cap per process (`torch.cuda.set_per_process_memory_fraction`) or give separate GPUs |
| "permission denied" on an extra volume | That storage class creates root-owned directories | `sudo chown $USER <mount>` inside the workspace |
| `nproc`/`free` show the whole node | Normal - they don't read container limits | Use step 9's commands |

## 12. Backup and uninstall

**Backup** the hub's database (accounts, passwords, resource assignments). With node-local storage it
exists on one disk only:

```bash
kubectl -n jhub cp "$(kubectl -n jhub get pod -l component=hub -o jsonpath='{.items[0].metadata.name}')":/srv/jupyterhub ./hub-backup-$(date +%F)
```

User data is in the users' volumes (step 10); back those up with your storage's tools.

**Uninstall** the hub but keep everyone's data:

```bash
helm -n jhub uninstall jhub          # removes the hub; user volumes and hub-db-dir stay
```

User volumes aren't part of the Helm release, and `hub-db-dir` is marked
`helm.sh/resource-policy: keep` in `values.yaml`, so both survive. Running `deploy.sh` again with
the same `NAMESPACE` and `RELEASE` picks them up - accounts, assignments and files are all back.

`kubectl delete namespace jhub` deletes **every volume in it** - all user data and the hub database.
Only do that when the data is no longer needed or is backed up.

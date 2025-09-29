
---

## ✅ Step-by-Step: Behind-the-Scenes Working

---

### 🔹 **Step 1: Pre-Setup (on Ubuntu & Kali)**

#### 🔧 System Prep

```bash
sudo apt update && sudo apt install -y curl wget ssh
```

* Updates package lists
* Installs basic tools for downloading (curl, wget)
* Installs SSH (optional for remote access)

```bash
sudo swapoff -a
```

* Disables swap (Kubelet requires swap to be off to avoid unpredictable memory usage)

```bash
sudo sed -i '/ swap / s/^/#/' /etc/fstab
```

* Comments out swap line in `/etc/fstab` to prevent it from re-enabling at boot

#### 🔧 Kernel Modules

```bash
sudo modprobe overlay
sudo modprobe br_netfilter
```

* Loads kernel modules needed for container filesystem (`overlay`) and bridged networking (`br_netfilter`)

#### 🔧 Sysctl Networking

```bash
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables=1
net.ipv4.ip_forward=1
net.bridge.bridge-nf-call-ip6tables=1
EOF
sudo sysctl --system
```

* Enables Linux bridge traffic to be processed by iptables
* Enables IPv4 forwarding (essential for pod communication across nodes)
* Applies all active sysctl configs

---

### 🔹 **Step 2: Install K3s on Ubuntu (Master Node)**

```bash
curl -sfL https://get.k3s.io | sh -
```

**Behind the scenes:**

* Downloads and installs the K3s binary to `/usr/local/bin/k3s`
* Creates and starts a systemd service: `k3s.service`
* Initializes:

  * `kube-apiserver`
  * `kube-controller-manager`
  * `kube-scheduler`
  * `containerd`
  * `kubelet`
  * `kube-proxy`
  * Embedded SQLite DB
  * CNI plugin (Flannel by default)
* Generates:

  * CA and TLS certs
  * `k3s.yaml` kubeconfig (stored at `/etc/rancher/k3s/k3s.yaml`)
* Creates a join token at:

  ```bash
  /var/lib/rancher/k3s/server/node-token
  ```

---

### 🔹 **Step 3: Install K3s Agent on Kali Linux**

```bash
curl -sfL https://get.k3s.io | K3S_URL=https://<MASTER_IP>:6443 K3S_TOKEN=<NODE_TOKEN> sh -
```

**Behind the scenes:**

* Installs the K3s binary
* Starts systemd service: `k3s-agent.service`
* Connects to master via:

  * HTTPS (`K3S_URL`)
  * Token (`K3S_TOKEN`) for auth
* Registers node with master (adds a `Node` object in the cluster)
* Starts:

  * `kubelet`
  * `kube-proxy`
  * `containerd`
  * Flannel CNI
* Sets up `/var/lib/rancher/k3s/agent/` for agent configs
* Downloads certs from master (secured via TLS)

---

### 🔹 **Step 4: Verify Cluster (on Ubuntu)**

```bash
sudo k3s kubectl get nodes
```

**Behind the scenes:**

* Contacts API server (`kube-apiserver`)
* Retrieves list of registered nodes from etcd (or embedded SQLite)
* Displays status reported by each node's kubelet
* Shows:

  * Node name
  * Readiness
  * Roles
  * K3s version

---

### 🔹 **Deploy Test App**

```bash
kubectl create deployment nginx --image=nginx
```

**Behind the scenes:**

* Sends deployment spec to the API server
* Scheduler assigns pod to an available node
* Kubelet on that node pulls the Nginx image via containerd
* Starts pod and reports status to the API server

```bash
kubectl expose deployment nginx --type=NodePort --port=80
```

**Behind the scenes:**

* Creates a `Service` object with type `NodePort`
* Allocates a port in range `30000–32767`
* Configures `kube-proxy` on each node to forward traffic to the pod
* Updates iptables rules via userspace or iptables mode

---

### 🔹 **Access the Service**

```bash
curl http://<MASTER_OR_AGENT_IP>:<NODEPORT>
```

**Behind the scenes:**

* External request hits node on `<NODEPORT>`
* `kube-proxy` forwards to the correct pod’s IP/port via iptables NAT rules

---

### 🔹 **Schedule Pod on Specific Node (Kali)**

```bash
kubectl label node <KALI_NODE_NAME> node-type=agent
```

**Behind the scenes:**

* Modifies the node object in Kubernetes with a new label

```yaml
spec:
  nodeSelector:
    node-type: agent
```

**Behind the scenes:**

* Scheduler matches the pod’s `nodeSelector` to the node label
* Schedules pod only on the Kali node

---

### 🔹 **Uninstall K3s**

**On master:**

```bash
/usr/local/bin/k3s-uninstall.sh
```

**On agent:**

```bash
/usr/local/bin/k3s-agent-uninstall.sh
```

**Behind the scenes:**

* Stops and disables systemd service
* Removes all K3s files:

  * Binaries (`/usr/local/bin/k3s`)
  * Configs (`/etc/rancher`)
  * Datastore (`/var/lib/rancher`)
  * Certs, CNI, containerd data
* Cleans up kubelet, systemd units, and logs

---


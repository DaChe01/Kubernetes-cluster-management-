# Lightweight Kubernetes Cluster Using K3s on Ubuntu and Kali Linux

This guide explains how to set up a lightweight Kubernetes cluster using **K3s** with two machines:

* **Ubuntu** machine as the **Control Plane (Master Node)**
* **Kali Linux** machine as the **Worker Node (Agent)**

---

## Features

* Lightweight installation (K3s binary size is under 100MB)
* Quick setup for local development and Kubernetes learning
* Secure connection between master and worker nodes
* Supports deploying and testing services on either machine

---

## System Requirements

* Two 64-bit machines or laptops:

  * One running **Ubuntu** (recommended for the master node)
  * One running **Kali Linux** (for the worker node)
* Stable network connection (LAN or SSH between machines)
* Minimum 2GB RAM and 2 CPU cores per machine
* Swap must be disabled on both systems

---

## Setup Instructions

### Step 1: Pre-Setup (Run on Both Ubuntu and Kali)

```bash
sudo apt update && sudo apt install -y curl wget ssh
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab

# Load required kernel modules
sudo modprobe overlay
sudo modprobe br_netfilter

# Enable bridge networking
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables=1
net.ipv4.ip_forward=1
net.bridge.bridge-nf-call-ip6tables=1
EOF

sudo sysctl --system
```

---

### Step 2: Install K3s on Ubuntu (Master Node)

Run the following command on the Ubuntu machine:

```bash
curl -sfL https://get.k3s.io | sh -
```

**Retrieve the node token:**

```bash
sudo cat /var/lib/rancher/k3s/server/node-token
```

**Find the master node IP address:**

```bash
ip a
```

---

### Step 3: Install K3s Agent on Kali Linux

Replace `<MASTER_IP>` and `<NODE_TOKEN>` with actual values:

```bash
curl -sfL https://get.k3s.io | K3S_URL=https://<MASTER_IP>:6443 K3S_TOKEN=<NODE_TOKEN> sh -
```

---

### Step 4: Verify Cluster (Run on Ubuntu)

```bash
sudo k3s kubectl get nodes
```

You should see both machines listed, showing **Ubuntu** as the master and **Kali** as the agent.

---

## Deploying a Test Application

```bash
kubectl create deployment nginx --image=nginx
kubectl expose deployment nginx --type=NodePort --port=80
kubectl get pods -o wide
kubectl get svc
```

**Test the service using curl or a web browser:**

```bash
curl http://<MASTER_OR_AGENT_IP>:<NODEPORT>
```

### Scheduling Pods on the Kali Agent (Optional)

Label the Kali node:

```bash
kubectl label node <KALI_NODE_NAME> node-type=agent
```

Then in your deployment YAML file, use:

```yaml
spec:
  nodeSelector:
    node-type: agent
```

---

## Uninstalling K3s

**On the master node:**

```bash
/usr/local/bin/k3s-uninstall.sh
```

**On the agent node:**

```bash
/usr/local/bin/k3s-agent-uninstall.sh
```

---

## Important Notes

* Both machines must be connected to the same network.
* Ensure that port **6443** is open on the master node for communication.
* K3s uses **containerd** as its container runtime by default.

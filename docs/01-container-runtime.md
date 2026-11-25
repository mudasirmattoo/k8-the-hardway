# Kubernetes Cluster — Manual Installation

## 1. Project Overview

This project documents the process of building a Kubernetes cluster manually, using [Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way) as a learning reference.

The objective is to understand Kubernetes architecture, its individual components, their installation and configuration, and how they communicate with each other.

The initial cluster setup is performed manually. Automation using Ansible will be introduced gradually after understanding the underlying processes.

### Learning objectives

- Understand Kubernetes architecture and its control-plane components.
- Understand container runtimes and the Container Runtime Interface (CRI).
- Learn how kubelet interacts with containerd.
- Understand Kubernetes networking and CNI.
- Configure certificates, authentication and TLS communication.
- Understand etcd and Kubernetes cluster state.
- Gradually automate the installation using Ansible.

---

## 2. Infrastructure

### Control Plane

| Property | Configuration |
|---|---|
| Hostname | `masterK8s` |
| Provider | Hetzner |
| Virtualization | KVM |
| Operating System | Ubuntu 26.04.1 LTS |
| Kernel | Linux 7.0.0-43-generic |
| Architecture | x86-64 |
| RAM | 8 GB |
| Root Disk | 75 GB |

### Worker Node

| Property | Configuration |
|---|---|
| Hostname | `bifrost` |
| Operating System | Ubuntu 26.04.1 LTS |
| Hardware | HP Notebook |
| CPU | Intel Core i3-5005U |
| RAM | 8 GB |
| Storage | 256 GB SSD |
| Status | Not currently online |

### Administration Machine

- Personal laptop running Arch Linux.
- Used for SSH access and cluster administration.

### Connectivity

[Tailscale](https://tailscale.com/) is used for private connectivity between the machines.

The Kubernetes Pod network has not yet been configured.

---

## 3. Installation Progress

### Current status

| Component | Version | Status |
|---|---|---|
| Ubuntu | 26.04.1 LTS | Installed |
| containerd | 2.4.2 | Installed and running |
| runc | 1.5.3 | Installed |
| CNI Plugins | 1.10.0 | Binaries installed |
| crictl | 1.37.0 | Installed and verified |
| kubelet | — | Not installed |
| kubeadm | — | Not installed |
| kubectl | — | Not installed |
| etcd | — | Not installed |
| Kubernetes API Server | — | Not installed |
| CNI implementation | — | Not configured |

---

## 4. Container Runtime Installation

Kubernetes requires a container runtime to execute containers inside Pods.

For this cluster, **containerd** is being used as the container runtime.

### 4.1 Install containerd

Version: `2.4.2`

Downloaded the official Linux AMD64 release archive from the [containerd GitHub releases](https://github.com/containerd/containerd/releases).

Extracted the binaries into `/usr/local`:

```bash
sudo tar -C /usr/local -xzvf containerd-2.4.2-linux-amd64.tar.gz
```

Verify installation:

```bash
containerd --version
```

### 4.2 Install runc

Version: `1.5.3`

`runc` is a low-level container runtime that containerd uses to create and execute containers according to the OCI Runtime Specification.

Installed the binary:

```bash
sudo install -m 755 runc.amd64 /usr/local/sbin/runc
```

Verify:

```bash
runc --version
```

### 4.3 Configure containerd systemd service

Downloaded the upstream containerd systemd service file and placed it at:

```text
/etc/systemd/system/containerd.service
```

Reload systemd:

```bash
sudo systemctl daemon-reload
```

Start containerd:

```bash
sudo systemctl start containerd
```

Enable automatic startup:

```bash
sudo systemctl enable containerd
```

Verify:

```bash
sudo systemctl status containerd
```

Expected state:

```text
Active: active (running)
```

Check whether the service is enabled:

```bash
systemctl is-enabled containerd
```

Expected output:

```text
enabled
```

### 4.4 Generate containerd configuration

Create the configuration directory:

```bash
sudo mkdir -p /etc/containerd
```

Generate the default configuration:

```bash
sudo containerd config default | sudo tee /etc/containerd/config.toml
```

Configuration file:

```text
/etc/containerd/config.toml
```

The generated configuration uses containerd configuration version 4.

### 4.5 Enable systemd cgroups

Kubernetes and containerd should use a consistent cgroup driver.

The systemd cgroup driver allows resource management to integrate with systemd.

Updated the following setting in `/etc/containerd/config.toml`:

```toml
[plugins.'io.containerd.cri.v1.runtime'.containerd.runtimes.runc.options]
    SystemdCgroup = true
```

Restart containerd:

```bash
sudo systemctl restart containerd
```

Verify the configuration:

```bash
grep -n -C 3 'SystemdCgroup' /etc/containerd/config.toml
```

Expected:

```toml
SystemdCgroup = true
```

### 4.6 Verify CRI plugin

Kubernetes communicates with containerd through the Container Runtime Interface (CRI).

Check the containerd plugins:

```bash
sudo ctr plugins ls | grep cri
```

The following plugins were verified as healthy:

```text
io.containerd.cri.v1 images       ok
io.containerd.cri.v1 runtime      ok
io.containerd.grpc.v1 cri         ok
```

This confirms that the CRI plugin is enabled and loaded.

---

## 5. Install CNI Plugin Binaries

Version: `1.10.0`

CNI stands for Container Network Interface.

It defines how container networking is configured through plugins.

Downloaded the official CNI plugins release archive from:

https://github.com/containernetworking/plugins/releases

Created the installation directory:

```bash
sudo mkdir -p /opt/cni/bin
```

Extracted the plugins:

```bash
sudo tar -C /opt/cni/bin -xzvf cni-plugins-linux-amd64-v1.10.0.tgz
```

The binaries are located at:

```text
/opt/cni/bin/
```

Some installed plugins include:

- `bridge`
- `loopback`
- `host-local`

**Important:** Installing CNI binaries does not configure the Kubernetes Pod network. A CNI implementation and its network configuration will be selected and installed later.

---

## 6. Install crictl

Version: `1.37.0`

`crictl` is a command-line utility used to interact with container runtimes implementing CRI.

It is useful for inspecting containers, images, Pods and runtime information without using Kubernetes commands.

Downloaded and installed:

```bash
VERSION="v1.37.0"

wget https://github.com/kubernetes-sigs/cri-tools/releases/download/${VERSION}/crictl-${VERSION}-linux-amd64.tar.gz

sudo tar zxvf crictl-${VERSION}-linux-amd64.tar.gz -C /usr/local/bin
```

Verify:

```bash
crictl version
```

### 6.1 Configure crictl

Created:

```text
/etc/crictl.yaml
```

Configuration:

```yaml
runtime-endpoint: unix:///run/containerd/containerd.sock
image-endpoint: unix:///run/containerd/containerd.sock
timeout: 10
debug: false
```

This allows crictl to use containerd as its default runtime endpoint.

### 6.2 Verify runtime connectivity

Run:

```bash
sudo crictl info
```

The following results were verified:

- Containerd endpoint: `/run/containerd/containerd.sock`
- RuntimeReady: `true`
- SystemdCgroup: `true`

The `NetworkReady` condition currently reports `false` because no actual CNI network configuration exists yet. This is expected at this stage.

---

## 7. Host Preparation

The following host-level preparation has also been completed.

### Kernel modules

Loaded:

```bash
sudo modprobe overlay
sudo modprobe br_netfilter
```

Made `br_netfilter` persistent through:

```text
/etc/modules-load.d/kubernetes.conf
```

### IPv4 forwarding

Verified:

```bash
sysctl net.ipv4.ip_forward
```

Current value:

```text
net.ipv4.ip_forward = 1
```

Persistent configuration has not yet been established.

---

## 8. Current Architecture

The runtime stack currently looks like this:

```text
                 masterK8s
                     |
                     |
                 crictl
                     |
                     | CRI
                     |
                 containerd
                     |
                     |
                   runc
                     |
                     |
                Linux Kernel
```

CNI plugin binaries are installed separately and will be used when the cluster networking implementation is configured.

---

## 9. Next Steps

The next phase will focus on installing Kubernetes components.

Planned sequence:

1. Install kubelet.
2. Install the remaining Kubernetes binaries as required by the manual installation approach.
3. Configure certificates and TLS authentication.
4. Install and configure etcd.
5. Configure the Kubernetes API server.
6. Configure the controller manager.
7. Configure the scheduler.
8. Configure kubelet and connect it to the control plane.
9. Install and configure the CNI implementation.
10. Bring the worker node online and join it to the cluster.

---

## 10. References

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way)
- [containerd Documentation](https://containerd.io/docs/)
- [containerd GitHub Releases](https://github.com/containerd/containerd/releases)
- [runc GitHub Releases](https://github.com/opencontainers/runc/releases)
- [CNI Plugins](https://github.com/containernetworking/plugins)
- [CRI Tools](https://github.com/kubernetes-sigs/cri-tools)

---

**Documentation status:** Container runtime installation and initial host preparation completed on `masterK8s`. Kubernetes control-plane installation has not yet started.

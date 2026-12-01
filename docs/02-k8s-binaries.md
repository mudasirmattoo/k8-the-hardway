# Kubernetes Control Plane — Binary Installation

## 1. Overview

This section documents the manual installation of Kubernetes control-plane binaries on the `masterK8s` node.

The Kubernetes version selected for this cluster is **v1.37.1**, following the official Kubernetes binary download documentation.

The binaries are downloaded directly from the official Kubernetes release repository and installed manually rather than through a package manager or kubeadm.

### Components installed

| Component | Purpose |
|---|---|
| kube-apiserver | Exposes the Kubernetes API and acts as the entry point for cluster operations. |
| kube-controller-manager | Runs controllers that maintain the desired state of the cluster. |
| kube-scheduler | Assigns newly created Pods to suitable nodes. |
| kubelet | Node agent responsible for managing Pods and communicating with the API server. |
| kubectl | Command-line utility for interacting with the Kubernetes API. |

**Note:** Installing these binaries does not configure or start the Kubernetes control plane. Certificates, configuration files and systemd service definitions are still required.

---

## 2. Kubernetes Version

Selected version:

```text
v1.37.1
```

Official Kubernetes download documentation:

https://kubernetes.io/docs/setup/release/

Official binary download base URL:

```text
https://dl.k8s.io/v1.37.1/bin/linux/amd64/
```

The server architecture was verified as:

```text
x86-64
```

Therefore, the Linux AMD64 binaries were selected.

---

## 3. Download Kubernetes Binaries

The following components were downloaded:

- kube-apiserver
- kube-controller-manager
- kube-scheduler
- kubelet
- kubectl

### 3.1 Download kube-apiserver

```bash
curl -LO https://dl.k8s.io/v1.37.1/bin/linux/amd64/kube-apiserver

curl -LO https://dl.k8s.io/v1.37.1/bin/linux/amd64/kube-apiserver.sha256
```

### 3.2 Download kube-controller-manager

```bash
curl -LO https://dl.k8s.io/v1.37.1/bin/linux/amd64/kube-controller-manager

curl -LO https://dl.k8s.io/v1.37.1/bin/linux/amd64/kube-controller-manager.sha256
```

### 3.3 Download kube-scheduler

```bash
curl -LO https://dl.k8s.io/v1.37.1/bin/linux/amd64/kube-scheduler

curl -LO https://dl.k8s.io/v1.37.1/bin/linux/amd64/kube-scheduler.sha256
```

### 3.4 Download kubelet

```bash
curl -LO https://dl.k8s.io/v1.37.1/bin/linux/amd64/kubelet

curl -LO https://dl.k8s.io/v1.37.1/bin/linux/amd64/kubelet.sha256
```

### 3.5 Download kubectl

```bash
curl -LO https://dl.k8s.io/v1.37.1/bin/linux/amd64/kubectl

curl -LO https://dl.k8s.io/v1.37.1/bin/linux/amd64/kubectl.sha256
```

---

## 4. Set Executable Permissions

Initially, the downloaded binaries did not have executable permissions.

Linux requires executable permission to run these files.

Applied executable permissions:

```bash
chmod +x kube-apiserver kube-controller-manager kube-scheduler kubelet kubectl
```

---

## 5. Verify Binary Versions

Before installation, the version of each binary was checked.

```bash
for bin in kube-apiserver kube-controller-manager kube-scheduler kubelet kubectl; do
    echo "===== $bin ====="
    ./"$bin" --version
done
```

The first four binaries reported:

```text
Kubernetes v1.37.1
```

For kubectl, the version was checked separately:

```bash
./kubectl version --client
```

All five binaries were confirmed to use Kubernetes v1.37.1.

---

## 6. Install Binaries System-wide

The binaries were installed into:

```text
/usr/local/bin/
```

This directory is commonly used for manually installed system-wide executables.

Installation command:

```bash
sudo install -o root -g root -m 0755 \
  kube-apiserver \
  kube-controller-manager \
  kube-scheduler \
  kubelet \
  kubectl \
  /usr/local/bin/
```

### Command explanation

| Option | Description |
|---|---|
| `install` | Copies files to the destination with specified permissions and ownership. |
| `-o root` | Sets root as the file owner. |
| `-g root` | Sets root as the file group. |
| `-m 0755` | Sets executable permissions. |
| `/usr/local/bin/` | Destination directory. |

---

## 7. Verify Installation

Verified that all five binaries were installed successfully:

```bash
ls -lh /usr/local/bin/{kube-apiserver,kube-controller-manager,kube-scheduler,kubelet,kubectl}
```

The resulting files had:

- Root ownership.
- Root group ownership.
- Executable permissions.
- Expected binary sizes.

The installed binaries were also verified using their system-wide commands:

```bash
kubelet --version

kube-apiserver --version

kubectl version --client
```

This confirmed that the executables could be located and invoked from the system PATH.

---

## 8. Installation Status

| Component | Version | Installation status |
|---|---|---|
| kube-apiserver | v1.37.1 | Installed |
| kube-controller-manager | v1.37.1 | Installed |
| kube-scheduler | v1.37.1 | Installed |
| kubelet | v1.37.1 | Installed |
| kubectl | v1.37.1 | Installed |

All binaries are currently installed but have not yet been configured as Kubernetes services.

---

## 9. What Comes Next?

The next phase focuses on Public Key Infrastructure (PKI) and TLS certificates.

Kubernetes components communicate with each other through authenticated and encrypted connections.

We will generate the required certificates and keys before configuring and starting the control-plane services.

Planned sequence:

1. Generate the Certificate Authority (CA).
2. Generate component-specific certificates and private keys.
3. Configure etcd certificates.
4. Configure API server certificates.
5. Generate kubeconfig files.
6. Configure systemd services.
7. Start and verify the control-plane components.

---

## 10. References

- [Kubernetes Official Documentation](https://kubernetes.io/docs/)
- [Kubernetes Release Downloads](https://kubernetes.io/releases/download/)
- [Kubernetes Binary Downloads](https://dl.k8s.io/)
- [Kubernetes PKI Certificates](https://kubernetes.io/docs/setup/best-practices/certificates/)
- [Kubernetes The Hard Way](https://github.com/kelseyhightower/kubernetes-the-hard-way)

---

**Documentation status:** Kubernetes v1.37.1 control-plane binaries downloaded, version-verified and installed on `masterK8s`. Configuration and service startup are pending.

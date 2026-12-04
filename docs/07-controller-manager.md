# 07 — Kubernetes Controller Manager

## 1. Purpose

The Kubernetes Controller Manager (`kube-controller-manager`) runs the control-plane controllers that continuously reconcile the cluster's observed state with its desired state.

Examples include the node, replication, namespace, endpoint, service-account, and garbage-collection controllers.

In this cluster, the controller-manager runs as a systemd service on `masterK8s` and connects to the API server using its own client certificate through a dedicated kubeconfig.

## 2. Environment and design decisions

| Item | Value |
|---|---|
| Host | `masterK8s` |
| Kubernetes version | `v1.37.1` |
| API server endpoint | `https://100.76.110.9:6443` |
| Kubernetes CA certificate | `/etc/kubernetes/pki/ca.crt` |
| Controller-manager certificate | `/etc/kubernetes/pki/controller-manager.crt` |
| Controller-manager private key | `/etc/kubernetes/pki/controller-manager.key` |
| Component kubeconfig | `/root/controller-manager.kubeconfig` |
| systemd unit | `/etc/systemd/system/kube-controller-manager.service` |
| Local secure endpoint | `127.0.0.1:10257` |
| Health endpoint | `https://127.0.0.1:10257/healthz` |

### CA private-key handling

The Kubernetes CA private key (`ca.key`) remains on the Arch Linux PKI workstation. It is not copied to `masterK8s`.

The built-in `csrsigning` controller normally requires access to a CA signing key. To preserve the offline-CA design, this controller is explicitly disabled with:

```text
--controllers=*,-csrsigning
```

Certificate signing will be handled separately from the PKI workstation when worker-node certificate bootstrapping is configured. This is a deliberate security trade-off: signing is not automatic through this controller-manager.

### Other configuration choices

- `--bind-address=127.0.0.1` keeps the controller-manager's HTTPS endpoint local to the host.
- `--secure-port=10257` uses the default secure endpoint port.
- `--leader-elect=true` enables leader election. This is useful if the control plane is later expanded to multiple controller-manager instances.
- `--root-ca-file=/etc/kubernetes/pki/ca.crt` supplies the Kubernetes CA certificate for service-account token Secrets.
- `--use-service-account-credentials=true` allows individual controllers to use their own service-account credentials.
- `--profiling=false` disables the profiling web interface.
- Pod CIDR allocation is not configured yet. `--cluster-cidr` and `--allocate-node-cidrs` will be considered after the cluster Pod network range is selected.
- The optional incoming-request flags `--authentication-kubeconfig` and `--authorization-kubeconfig` were inspected but not configured. The secure endpoint is bound to loopback and is not exposed over Tailscale.

## 3. Component kubeconfig

The controller-manager uses a dedicated kubeconfig rather than the administrator's kubeconfig.

### Cluster entry

```bash
umask 077

kubectl config set-cluster kubernetes \
  --certificate-authority=/etc/kubernetes/pki/ca.crt \
  --embed-certs=true \
  --server=https://100.76.110.9:6443 \
  --kubeconfig=/root/controller-manager.kubeconfig
```

Result:

```text
Cluster "kubernetes" set.
```

### Credentials entry

```bash
kubectl config set-credentials system:kube-controller-manager \
  --client-certificate=/etc/kubernetes/pki/controller-manager.crt \
  --client-key=/etc/kubernetes/pki/controller-manager.key \
  --embed-certs=true \
  --kubeconfig=/root/controller-manager.kubeconfig
```

Result:

```text
User "system:kube-controller-manager" set.
```

The kubeconfig user name matches the certificate identity, whose Common Name is `system:kube-controller-manager`.

### Context

```bash
kubectl config set-context system:kube-controller-manager@kubernetes \
  --cluster=kubernetes \
  --user=system:kube-controller-manager \
  --kubeconfig=/root/controller-manager.kubeconfig
```

Result:

```text
Context "system:kube-controller-manager@kubernetes" created.
```

Activate the context in this kubeconfig:

```bash
kubectl config use-context system:kube-controller-manager@kubernetes \
  --kubeconfig=/root/controller-manager.kubeconfig
```

Result:

```text
Switched to context "system:kube-controller-manager@kubernetes".
```

### Kubeconfig structure check

Command:

```bash
kubectl config view \
  --kubeconfig=/root/controller-manager.kubeconfig \
  --minify \
  --raw=false
```

Observed output (certificate and key data are intentionally omitted by `--raw=false`):

```yaml
apiVersion: v1
clusters:
- cluster:
    certificate-authority-data: DATA+OMITTED
    server: https://100.76.110.9:6443
  name: kubernetes
contexts:
- context:
    cluster: kubernetes
    user: system:kube-controller-manager
  name: system:kube-controller-manager@kubernetes
current-context: system:kube-controller-manager@kubernetes
kind: Config
users:
- name: system:kube-controller-manager
  user:
    client-certificate-data: DATA+OMITTED
    client-key-data: DATA+OMITTED
```

The CA certificate, client certificate, and private key are embedded in the kubeconfig. The administrator kubeconfig at `/root/.kube/config` remains separate and unchanged.

**Security note:** `/root/controller-manager.kubeconfig` contains the controller-manager private key. Keep it readable only by root and do not commit it to Git or share it.

## 4. systemd service

File: `/etc/systemd/system/kube-controller-manager.service`

```ini
[Unit]
Description=Kubernetes Controller Manager
Documentation=https://kubernetes.io/docs/reference/command-line-tools-reference/kube-controller-manager/
Wants=network-online.target
After=network-online.target kube-apiserver.service
Requires=kube-apiserver.service

[Service]
Type=exec
ExecStart=/usr/local/bin/kube-controller-manager \
  --kubeconfig=/root/controller-manager.kubeconfig \
  --bind-address=127.0.0.1 \
  --secure-port=10257 \
  --leader-elect=true \
  --root-ca-file=/etc/kubernetes/pki/ca.crt \
  --use-service-account-credentials=true \
  --controllers=*,-csrsigning \
  --profiling=false

Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### Unit details

- `After=network-online.target kube-apiserver.service` establishes startup ordering.
- `Requires=kube-apiserver.service` makes the API server a required dependency.
- `Type=exec` tells systemd to consider startup successful once the service process has been executed.
- `ExecStart` launches the controller-manager with its component-specific kubeconfig and selected options.
- `Restart=on-failure` restarts the process if it exits unsuccessfully.
- `RestartSec=5` waits five seconds before a restart attempt.
- `WantedBy=multi-user.target` allows the service to be enabled for normal multi-user startup.

The unit does not specify `User=` or `Group=`, so systemd runs it as root. This is currently necessary because the kubeconfig is stored under `/root`.

## 5. Unit verification and activation

### Syntax verification

Command:

```bash
systemd-analyze verify /etc/systemd/system/kube-controller-manager.service
```

Observed output:

```text
/usr/lib/systemd/system/system-xfs_scrub.slice:15: Support for option CPUAccounting= has been removed and it is ignored
```

This warning refers to an unrelated system-wide XFS scrub slice. No error was reported for `kube-controller-manager.service`.

### Reload systemd

```bash
systemctl daemon-reload
```

The command returned silently, indicating success.

### Enable at boot

```bash
systemctl enable kube-controller-manager
```

Observed output:

```text
Created symlink '/etc/systemd/system/multi-user.target.wants/kube-controller-manager.service' → '/etc/systemd/system/kube-controller-manager.service'.
```

### Start the service

```bash
systemctl start kube-controller-manager
```

The command returned without an error.

## 6. Verification results

### Service status

Command:

```bash
systemctl status kube-controller-manager --no-pager
```

Observed key values:

```text
kube-controller-manager.service - Kubernetes Controller Manager
Loaded: loaded (/etc/systemd/system/kube-controller-manager.service; enabled; preset: enabled)
Active: active (running)
Main PID: 96735 (kube-controller)
Memory: 37.4M (peak: 37.7M)
```

The service was active and running.

### Controller initialization

The service log included:

```text
"Caches are synced"
"Garbage collector: all resource monitors have synced"
"Proceeding to collect garbage"
```

These messages indicate that the controller-manager's informer caches and garbage-collector resource monitors synchronized successfully.

### Health endpoint

Command:

```bash
curl -k https://127.0.0.1:10257/healthz
```

Observed output:

```text
ok
```

The `-k` option skips TLS certificate verification for this local diagnostic request. It does not change the verification behavior of the API server connection or other clients.

**Result:** the controller-manager process is running and its local health endpoint responds successfully.

## 7. Final configuration summary

| Check | Result |
|---|---|
| Dedicated kubeconfig created | Passed |
| Correct API server endpoint in kubeconfig | Passed |
| Component identity configured | Passed |
| Context created and activated | Passed |
| systemd unit syntax verification | Passed; only unrelated system warning |
| systemd daemon reload | Passed |
| Service enabled | Passed |
| Service started | Passed |
| Service active | Passed |
| Informer caches synchronized | Passed |
| Local `/healthz` endpoint | Passed (`ok`) |

## 8. Deferred work and limitations

The following are intentionally not claimed as complete:

1. **CSR signing:** `csrsigning` is disabled because the Kubernetes CA private key remains on Arch. Certificate signing will be performed separately.
2. **Pod CIDR allocation:** no `--cluster-cidr` or `--allocate-node-cidrs` setting has been selected. This depends on the eventual Pod network design.
3. **Worker-node operation:** node registration, kubelet operation, and Pod scheduling have not yet been validated.
4. **End-to-end workload networking:** CNI has not yet been configured.
5. **High availability:** leader election is enabled, but this is currently a single-controller-manager instance, not an HA control plane.

## 9. Useful operations

```bash
# Check service status
systemctl status kube-controller-manager --no-pager

# Follow service logs
journalctl -u kube-controller-manager -f

# View recent service logs
journalctl -u kube-controller-manager -n 50 --no-pager

# Restart after a unit-file change
systemctl daemon-reload
systemctl restart kube-controller-manager

# Check local health endpoint
curl -k https://127.0.0.1:10257/healthz
```

---

**Phase status:** Controller-manager configured, enabled, running, and health-checked on `masterK8s` (Kubernetes `v1.37.1`).


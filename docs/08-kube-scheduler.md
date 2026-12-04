# 08 — Kubernetes Scheduler

## Overview

This phase configures the Kubernetes Scheduler on `masterK8s`.

The scheduler watches for Pods that have not yet been assigned to a node, selects a suitable node, and records the binding through the Kubernetes API.

### Environment

| Item | Value |
|---|---|
| Node | `masterK8s` |
| Kubernetes version | `v1.37.1` |
| Scheduler binary | `/usr/local/bin/kube-scheduler` |
| API endpoint | `https://100.76.110.9:6443` |
| Scheduler secure health endpoint | `https://127.0.0.1:10259` |
| Scheduler kubeconfig | `/root/scheduler.kubeconfig` |
| Scheduler configuration | `/etc/kubernetes/scheduler-config.yaml` |
| systemd unit | `/etc/systemd/system/kube-scheduler.service` |

The Kubernetes CA private key remains on the Arch PKI workstation. The scheduler uses a client certificate signed by the Kubernetes CA; it does not need the CA private key.

---

## 1. Scheduler client certificate

The scheduler client certificate and key had already been created and installed in:

```text
/etc/kubernetes/pki/scheduler.crt
/etc/kubernetes/pki/scheduler.key
```

The certificate identity is:

- Common Name (CN): `system:kube-scheduler`
- Extended Key Usage: `clientAuth`
- Issuer: Kubernetes CA

The scheduler presents this identity when communicating with the API server.

---

## 2. Create the scheduler kubeconfig

A dedicated kubeconfig was created for the scheduler. `umask 077` ensures newly created files are not accessible to group or other users by default.

```bash
umask 077

kubectl config set-cluster kubernetes \
  --certificate-authority=/etc/kubernetes/pki/ca.crt \
  --embed-certs=true \
  --server=https://100.76.110.9:6443 \
  --kubeconfig=/root/scheduler.kubeconfig

kubectl config set-credentials system:kube-scheduler \
  --client-certificate=/etc/kubernetes/pki/scheduler.crt \
  --client-key=/etc/kubernetes/pki/scheduler.key \
  --embed-certs=true \
  --kubeconfig=/root/scheduler.kubeconfig

kubectl config set-context system:kube-scheduler@kubernetes \
  --cluster=kubernetes \
  --user=system:kube-scheduler \
  --kubeconfig=/root/scheduler.kubeconfig

kubectl config use-context system:kube-scheduler@kubernetes \
  --kubeconfig=/root/scheduler.kubeconfig
```

The kubeconfig embeds the CA certificate, scheduler client certificate, and scheduler private key. Treat `/root/scheduler.kubeconfig` as sensitive because it contains the private key.

---

## 3. Generate and customize the scheduler configuration

In Kubernetes v1.37.1, the scheduler supports the structured `KubeSchedulerConfiguration` file. Several older command-line flags, including `--kubeconfig` and `--profiling`, are deprecated or ignored when `--config` is supplied.

A default configuration was generated using the scheduler kubeconfig:

```bash
kube-scheduler \
  --kubeconfig=/root/scheduler.kubeconfig \
  --write-config-to=/tmp/kube-scheduler-default.yaml
```

The generated file was copied into the Kubernetes configuration directory:

```bash
cp /tmp/kube-scheduler-default.yaml /etc/kubernetes/scheduler-config.yaml
```

The following settings were customized:

```yaml
clientConnection:
  kubeconfig: /root/scheduler.kubeconfig

enableContentionProfiling: false
enableProfiling: false

leaderElection:
  leaderElect: true
  leaseDuration: 15s
  renewDeadline: 10s
  resourceLock: leases
  resourceName: kube-scheduler
  resourceNamespace: kube-system
  retryPeriod: 2s
```

The other generated defaults, including the default scheduler profile and plugin configuration, were retained.

### Configuration validation

The configuration was validated by asking the scheduler to read it and write its resolved configuration:

```bash
kube-scheduler \
  --config=/etc/kubernetes/scheduler-config.yaml \
  --write-config-to=/tmp/kube-scheduler-validated.yaml
```

The command successfully wrote `/tmp/kube-scheduler-validated.yaml`.

Messages about default plugins being explicitly reconfigured were emitted because the generated configuration lists the default plugins explicitly. They did not prevent configuration validation or scheduler startup.

---

## 4. Scheduler RBAC checks

Before configuring the scheduler's secure endpoint authentication and authorization, the following permission checks were run as the cluster administrator while impersonating the scheduler identity:

```bash
kubectl auth can-i create tokenreviews.authentication.k8s.io \
  --as=system:kube-scheduler

kubectl auth can-i create subjectaccessreviews.authorization.k8s.io \
  --as=system:kube-scheduler
```

Both checks returned:

```text
yes
```

These checks confirm that the impersonated scheduler identity is authorized for the requested API operations.

---

## 5. Create the systemd service

The scheduler runs as a systemd service. Its configuration file supplies the scheduler's main settings; the command-line options below configure the secure endpoint and its authentication/authorization kubeconfigs.

`/etc/systemd/system/kube-scheduler.service`:

```ini
[Unit]
Description=Kubernetes Scheduler
Documentation=https://kubernetes.io/docs/reference/command-line-tools-reference/kube-scheduler/
Wants=network-online.target
After=network-online.target kube-apiserver.service
Requires=kube-apiserver.service

[Service]
Type=exec
ExecStart=/usr/local/bin/kube-scheduler \
  --config=/etc/kubernetes/scheduler-config.yaml \
  --authentication-kubeconfig=/root/scheduler.kubeconfig \
  --authorization-kubeconfig=/root/scheduler.kubeconfig \
  --bind-address=127.0.0.1 \
  --secure-port=10259

Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Key choices:

- `--config` loads the structured scheduler configuration.
- `--authentication-kubeconfig` lets the scheduler resolve client certificate authentication information for requests to its secure endpoint.
- `--authorization-kubeconfig` lets the scheduler perform authorization checks for requests to that endpoint.
- `--bind-address=127.0.0.1` keeps the scheduler's secure endpoint local to the control-plane node.
- `--secure-port=10259` selects the scheduler's HTTPS endpoint.
- `Type=exec` tells systemd to consider startup successful once the process has been executed.

### Verify and start

The unit was checked:

```bash
systemd-analyze verify /etc/systemd/system/kube-scheduler.service
```

The only reported warning concerned the unrelated system unit `system-xfs_scrub.slice`; no scheduler unit error was reported.

The service was then enabled and started:

```bash
systemctl daemon-reload
systemctl enable kube-scheduler
systemctl start kube-scheduler
```

---

## 6. Runtime verification

The service status showed:

```text
kube-scheduler.service - Kubernetes Scheduler
Loaded: loaded (/etc/systemd/system/kube-scheduler.service; enabled; preset: enabled)
Active: active (running)
```

The scheduler logs confirmed:

- Scheduler version `v1.37.1` started.
- Secure serving was enabled on `127.0.0.1:10259`.
- Authentication and request-header CA controllers started.
- The scheduler successfully acquired the leader-election lease `kube-system/kube-scheduler`.
- Scheduler caches synced.

### Health checks

The scheduler secure endpoint uses HTTPS, not HTTP. Using `http://` returns a `400 Bad Request` response indicating that the client sent HTTP to an HTTPS server. That response is a protocol mismatch, not evidence that the scheduler process is unhealthy.

The following HTTPS checks both returned `ok`:

```bash
curl -k https://127.0.0.1:10259/readyz
curl -k https://127.0.0.1:10259/livez
```

To put a blank line after each response so the next shell prompt appears on a separate line, append `&& echo`:

```bash
curl -k https://127.0.0.1:10259/readyz && echo
curl -k https://127.0.0.1:10259/livez && echo
```

`-k` skips certificate verification for this local diagnostic request. It does not disable HTTPS encryption.

---

## 7. Current status and remaining work

The scheduler service is enabled and running. It has acquired its leader-election lease, synced its caches, and passed its local readiness and liveness checks.

This confirms that the scheduler process is operational and can initialize its control-plane components. It does **not** yet prove that Pods can be scheduled successfully onto a worker: the worker node has not yet been configured, and the cluster networking/CNI setup is still pending.

Next phase: prepare `bifrost` as a Kubernetes worker node, including its container runtime, kubelet, kube-proxy, certificates/kubeconfigs, and later CNI configuration.

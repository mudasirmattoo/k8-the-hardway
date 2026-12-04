# 06 — Admin kubeconfig

This document records creation and use of the administrator kubeconfig on `masterK8s`. It includes the commands used, their purpose, and the successful API tests. Certificate and private-key checks completed in the earlier PKI phase are not repeated here.

## 1. Environment

| Item | Value |
|---|---|
| Host | `masterK8s` |
| Kubernetes / kubectl version | `v1.37.1` |
| API server | `https://100.76.110.9:6443` |
| Kubernetes CA | `/etc/kubernetes/pki/ca.crt` |
| Admin certificate | `/etc/kubernetes/pki/admin.crt` |
| Admin private key | `/etc/kubernetes/pki/admin.key` |
| Working kubeconfig | `/root/admin.kubeconfig` |
| Default kubectl kubeconfig | `/root/.kube/config` |

The admin certificate has Common Name `admin` and Organization `system:masters`. The `system:masters` group is highly privileged. Treat the admin private key and any kubeconfig containing it as sensitive credentials.

`/etc/kubernetes/pki/admin.conf` is an OpenSSL CSR configuration file, not a kubectl kubeconfig.

## 2. Kubeconfig concepts

A kubeconfig stores connection and authentication information:

- **Cluster:** API server address and CA certificate used to verify its serving certificate.
- **User:** Client identity and credentials presented to the API server.
- **Context:** Associates a cluster with a user and optionally a default namespace.

Our entries are:
- Cluster: `kubernetes`
- User: `admin`
- Context: `admin@kubernetes`
- API endpoint: `https://100.76.110.9:6443`

## 3. Create the kubeconfig

Commands were run as `root` because the CA certificate and admin private key are in the root-protected PKI directory, and the kubeconfig is stored under `/root`.

### Set restrictive file creation permissions

```bash
umask 077
```

`umask 077` removes group and other permissions from newly created files. The intended kubeconfig mode is `0600 = rw-------`.

### Add the cluster

```bash
kubectl config set-cluster kubernetes \
  --certificate-authority=/etc/kubernetes/pki/ca.crt \
  --embed-certs=true \
  --server=https://100.76.110.9:6443 \
  --kubeconfig=/root/admin.kubeconfig
```

- `set-cluster kubernetes` creates or updates the cluster entry.
- `--certificate-authority` selects the CA used to validate the API server's HTTPS certificate.
- `--embed-certs=true` embeds the CA certificate in the kubeconfig.
- `--server` sets the API server URL.
- `--kubeconfig` selects the output file.

Observed result: `Cluster "kubernetes" set.`

### Add the admin user

```bash
kubectl config set-credentials admin \
  --client-certificate=/etc/kubernetes/pki/admin.crt \
  --client-key=/etc/kubernetes/pki/admin.key \
  --embed-certs=true \
  --kubeconfig=/root/admin.kubeconfig
```

- `set-credentials admin` creates or updates the user entry.
- `--client-certificate` selects the admin client certificate.
- `--client-key` selects its matching private key.
- `--embed-certs=true` embeds the client certificate and private key in the kubeconfig.

Observed result: `User "admin" set.`

Because the private key is embedded, protect this kubeconfig like the private key itself.

### Create a context

```bash
kubectl config set-context admin@kubernetes \
  --cluster=kubernetes \
  --user=admin \
  --kubeconfig=/root/admin.kubeconfig
```

The context named `admin@kubernetes` associates the `kubernetes` cluster entry with the `admin` user entry. No namespace was specified, so kubectl uses the `default` namespace unless overridden.

Observed result: `Context "admin@kubernetes" created.`

### Select the current context

```bash
kubectl config use-context admin@kubernetes \
  --kubeconfig=/root/admin.kubeconfig
```

This selects `admin@kubernetes` as the current context in this kubeconfig.

## 4. Test the kubeconfig

### Query API server version

The first attempt used `-kubeconfig` (one leading hyphen). Kubectl did not load the intended kubeconfig and attempted its default `localhost:8080` endpoint. The corrected option has two leading hyphens:

```bash
kubectl --kubeconfig=/root/admin.kubeconfig get --raw=/version
```

Observed response included:

```json
{
  "major": "1",
  "minor": "37",
  "gitVersion": "v1.37.1",
  "platform": "linux/amd64"
}
```

This confirms kubectl loaded the kubeconfig, reached the configured API server, validated the server certificate using the embedded CA, and authenticated using the embedded admin credentials.

### List namespaces

```bash
kubectl --kubeconfig=/root/admin.kubeconfig get namespaces
```

Observed result:

```text
NAME              STATUS   AGE
default           Active   15h
kube-node-lease   Active   15h
kube-public       Active   15h
kube-system       Active   15h
```

This verifies that the admin identity can authenticate and is authorized to list namespace resources.

## 5. Install as root's default kubectl configuration

To avoid specifying `--kubeconfig` for every command, the file was copied to kubectl's conventional default path:

```bash
mkdir -p /root/.kube

install -m 0600 /root/admin.kubeconfig /root/.kube/config
```

- `mkdir -p` creates `/root/.kube` if needed.
- `install` copies the file and applies the requested permissions.
- `-m 0600` sets `rw-------` (owner read/write only).

### Test the default location

```bash
kubectl get namespaces
```

Observed result:

```text
NAME              STATUS   AGE
default           Active   15h
kube-node-lease   Active   15h
kube-public       Active   15h
kube-system       Active   15h
```

This confirms kubectl automatically loads `/root/.kube/config` when no alternate kubeconfig is specified.

## 6. Security notes

- `/root/admin.kubeconfig` and `/root/.kube/config` contain embedded admin credentials, including the admin private key.
- Keep both files restricted to root (`0600 = rw-------`).
- Do not commit either file to Git or share it in chat, tickets, or logs.
- `system:masters` is highly privileged. Use this identity only for administrative operations.
- This kubeconfig is configured for root on `masterK8s`; it is not automatically available to other users or machines.

## 7. Completion and next work

Completed:
- Cluster entry created with embedded Kubernetes CA certificate.
- Admin user entry created with embedded client certificate and private key.
- `admin@kubernetes` context created and selected.
- Authenticated `/version` request succeeded through kubectl.
- Namespace listing succeeded using the explicit kubeconfig.
- Kubeconfig installed at `/root/.kube/config`.
- Namespace listing succeeded without specifying `--kubeconfig`.

Admin kubectl access is working. Next is the kube-controller-manager kubeconfig and systemd service, followed by kube-scheduler configuration.

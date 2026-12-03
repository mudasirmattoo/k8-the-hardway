# Kubernetes PKI Setup — Progress and Reference

**Cluster:** `masterK8s`  
**PKI directory on control-plane node:** `/etc/kubernetes/pki/`  
**PKI workstation:** Arch Linux  
**API endpoint planned:** `100.76.110.9:6443`  
**Service CIDR planned:** `10.96.0.0/12`  
**Cluster DNS domain planned:** `cluster.local`  
**Status date:** 3 December 2026

---

## 1. Scope and current status

This document records the manual PKI work completed so far for the Kubernetes cluster. It is intended as a working reference, not as proof that the control plane is configured or running.

The certificate authorities (CAs) were created on the Arch Linux workstation. Component private keys were generated on `masterK8s`; CSRs were transferred to Arch for signing; signed certificates were transferred back to `masterK8s`.

**Important:** The certificates and keys being present does not mean Kubernetes components are already configured to use them. The API server, controller manager, scheduler, etcd, kubelets, kubeconfigs, and service-account settings still need their configuration and validation.

## 2. PKI design and trust boundaries

Three separate CAs were created on Arch:

| CA | Certificate | Private key | Intended use |
|---|---|---|---|
| Kubernetes CA | `ca.crt` | `ca.key` | Kubernetes API and component certificates |
| etcd CA | `etcd-ca.crt` | `etcd-ca.key` | etcd certificates |
| Front-proxy CA | `front-proxy-ca.crt` | `front-proxy-ca.key` | API aggregation/front-proxy certificates |

The CA private keys should remain on the Arch PKI workstation and should not be copied to cluster nodes. Only the certificates and keys needed by a particular component should be distributed to that component.

### Certificate workflow

1. Generate a component private key on the machine that owns the identity.
2. Create a CSR (Certificate Signing Request) using that private key and a configuration file.
3. Copy the CSR to the Arch PKI workstation.
4. Sign the CSR with the appropriate CA.
5. Verify the signed certificate against that CA certificate.
6. Copy the signed certificate back to the component's machine.
7. Verify that the installed certificate matches its private key.

A CSR contains the public key and requested identity/extensions. It does not contain the private key.

## 3. Completed certificates and keys

The following items were created and installed on `masterK8s`.

| Files | Subject / identity | Purpose | Signing CA |
|---|---|---|---|
| `apiserver.crt`, `apiserver.key` | `CN=kube-apiserver` | API server TLS serving identity | Kubernetes CA |
| `apiserver-etcd-client.crt`, `.key` | `CN=kube-apiserver-etcd-client` | API server authenticates as a TLS client to etcd | etcd CA |
| `apiserver-kubelet-client.crt`, `.key` | `CN=system:kube-apiserver`, `O=system:masters` | API server authenticates as a TLS client to kubelets | Kubernetes CA |
| `front-proxy-client.crt`, `.key` | `CN=front-proxy-client` | API aggregation front-proxy client identity | Front-proxy CA |
| `controller-manager.crt`, `.key` | `CN=system:kube-controller-manager` | Controller manager authenticates to the API server | Kubernetes CA |
| `scheduler.crt`, `.key` | `CN=system:kube-scheduler` | Scheduler authenticates to the API server | Kubernetes CA |
| `admin.crt`, `.key` | `CN=admin`, `O=system:masters` | Administrator client identity for kubectl | Kubernetes CA |
| `sa.key`, `sa.pub` | RSA key pair; not an X.509 certificate | ServiceAccount JWT signing and verification | Not CA-signed |

### API server serving certificate SANs

The API server CSR requested these Subject Alternative Names:

- IP: `100.76.110.9` — planned Tailscale API endpoint
- IP: `127.0.0.1`
- IP: `10.96.0.1` — planned Kubernetes Service IP
- DNS: `masterK8s`
- DNS: `kubernetes`
- DNS: `kubernetes.default`
- DNS: `kubernetes.default.svc`
- DNS: `kubernetes.default.svc.cluster.local`

These SANs reflect the endpoint, Service CIDR, and cluster DNS choices made during setup. If any of those choices change, review the serving certificate SANs before starting the API server.

## 4. Certificate usage and identities

### API server serving certificate

`apiserver.crt` is a server certificate. It authenticates the API server to clients such as `kubectl`. It includes SANs for the planned API endpoint and Kubernetes service names, and uses the TLS `serverAuth` extended key usage.

### API server etcd client certificate

`apiserver-etcd-client.crt` is a client certificate signed by the etcd CA. It lets the API server authenticate to etcd. It uses `clientAuth`.

### API server kubelet client certificate

`apiserver-kubelet-client.crt` identifies the API server when it connects to kubelets. Its subject is `CN=system:kube-apiserver`, `O=system:masters`. The `system:masters` group is highly privileged and the associated private key must be protected.

### Front-proxy client certificate

`front-proxy-client.crt` is used for the API aggregation trust path. It is signed by the separate front-proxy CA, not by the Kubernetes CA or etcd CA.

### Controller manager and scheduler client certificates

- `controller-manager.crt`: `CN=system:kube-controller-manager`
- `scheduler.crt`: `CN=system:kube-scheduler`

Both are client certificates used by their respective control-plane components to authenticate to the API server.

### Administrator client certificate

`admin.crt` has subject `CN=admin`, `O=system:masters`. This identity belongs to the highly privileged `system:masters` group. Protect its private key carefully.

**Naming clarification:** `/etc/kubernetes/pki/admin.conf` is the OpenSSL CSR configuration file used to create `admin.csr`. It is not a Kubernetes `kubeconfig` file. A separate kubeconfig still needs to be generated.

### ServiceAccount signing key pair

Kubernetes ServiceAccount tokens are JWTs, not X.509 client certificates.

- `sa.key`: private key used to sign tokens.
- `sa.pub`: public key used to verify signatures.

These keys will need to be referenced in the appropriate API server and controller-manager configuration. The exact flags and behavior must be checked against the Kubernetes version being deployed.

## 5. File permissions

The current component private keys on `masterK8s` use mode `0600`, and certificates, CSRs, and OpenSSL configuration files use mode `0644`.

| Mode | Symbolic form | Meaning |
|---:|---|---|
| `0600` | `rw-------` | Owner can read and write; group and others have no access |
| `0644` | `rw-r--r--` | Owner can read/write; group and others can read |
| `0700` | `rwx------` | Owner can list/read/write/traverse a directory; others have no access |
| `0755` | `rwxr-xr-x` | Owner can read/write/traverse; group and others can read/traverse |

The PKI directory itself was observed as `drwx------` (`0700`), owned by `root:root`.

Private keys must remain restricted. Certificates and public keys are not secret in the same way, but should still be distributed only where needed.

## 6. Verification performed

The following verification methods were used during setup:

### Verify a private RSA key

```bash
openssl rsa -in component.key -check -noout
```

Expected result:

```text
RSA key ok
```

### Verify a CSR signature and inspect its subject

```bash
openssl req -in component.csr -noout -verify -subject
```

### Verify a certificate against its issuing CA

Run this on the PKI workstation where the CA certificate is available:

```bash
openssl verify -CAfile ca.crt component.crt
```

Use the appropriate CA certificate for each certificate. For example, `apiserver-etcd-client.crt` must be verified against `etcd-ca.crt`, and `front-proxy-client.crt` against `front-proxy-ca.crt`.

### Verify that a certificate and private key match

Certificate public-key hash:

```bash
openssl x509 -in component.crt -pubkey -noout |
openssl pkey -pubin -outform DER |
sha256sum
```

Private-key public-component hash:

```bash
openssl pkey -in component.key -pubout -outform DER |
sha256sum
```

The two hashes must be identical.

### Inspect a certificate

```bash
openssl x509 -in component.crt -noout \
  -subject -issuer -dates -ext extendedKeyUsage
```

For the API server serving certificate, inspect SANs as well:

```bash
openssl x509 -in apiserver.crt -noout -ext subjectAltName
```

## 7. Current `masterK8s` PKI inventory

The uploaded directory listing showed the following files:

```text
admin.conf
admin.crt
admin.csr
admin.key
apiserver-csr.conf
apiserver.crt
apiserver.csr
apiserver.key
apiserver-etcd-client.conf
apiserver-etcd-client.crt
apiserver-etcd-client.csr
apiserver-etcd-client.key
apiserver-kubelet-client.conf
apiserver-kubelet-client.crt
apiserver-kubelet-client.csr
apiserver-kubelet-client.key
controller-manager.conf
controller-manager.crt
controller-manager.csr
controller-manager.key
front-proxy-client.conf
front-proxy-client.crt
front-proxy-client.csr
front-proxy-client.key
sa.key
sa.pub
scheduler.conf
scheduler.crt
scheduler.csr
scheduler.key
```

The three CA certificate/private-key pairs were not present in this `masterK8s` listing, consistent with keeping the CA material on Arch.

## 8. Remaining work

The following work was not shown as completed in the supplied PKI inventory and should be handled before the corresponding services are configured and started:

1. **etcd server certificate** — server identity for etcd, signed by the etcd CA.
2. **etcd peer certificate** — required if the etcd topology/configuration uses peer TLS; determine exact SANs and peer settings from the planned topology.
3. **Kubelet identities** — create or configure worker/control-plane kubelet client and serving certificates, or use a properly configured TLS bootstrap workflow.
4. **CA distribution** — install only the CA certificates required by each component; do not distribute CA private keys.
5. **Kubeconfigs** — create kubeconfigs for the administrator, controller manager, scheduler, and kubelet(s), with the correct API endpoint and credentials.
6. **Component configuration** — configure API server, controller manager, scheduler, etcd, and kubelets with the correct certificate, key, and CA paths.
7. **ServiceAccount configuration** — configure signing and verification keys consistently for the Kubernetes version in use.
8. **Validation** — verify certificate SANs, issuers, validity dates, usages, file ownership, and connectivity before starting services.

Do not treat this list as a claim that every cluster topology requires an identical set of etcd peer certificates. Confirm the etcd deployment topology and the exact Kubernetes version's requirements first.

## 9. Security reminders

- Keep `ca.key`, `etcd-ca.key`, and `front-proxy-ca.key` on the protected Arch PKI workstation.
- Never copy CA private keys to `masterK8s` or worker nodes.
- Keep component private keys at `0600` (`rw-------`) unless a documented service account/ownership model requires a carefully considered change.
- Treat `admin.key` and the API server kubelet client key as highly sensitive because their identities are highly privileged.
- Do not send private keys through chat, tickets, or logs.
- Back up CA private keys securely and separately.
- Re-check certificate expiry and SANs when endpoint or cluster network settings change.

## 10. Official references

- Kubernetes PKI certificates: https://kubernetes.io/docs/setup/best-practices/certificates/
- Kubernetes ServiceAccount administration: https://kubernetes.io/docs/reference/access-authn-authz/service-accounts-admin/
- Kubernetes authentication: https://kubernetes.io/docs/reference/access-authn-authz/authentication/

---

**Status:** Core control-plane client/serving certificates and ServiceAccount signing keys have been generated and their key pairs checked. The cluster is not yet fully configured or ready to start based on this PKI inventory alone.


# Appendix A — Actual commands executed

This appendix collects the concrete commands used in this setup. It uses the actual filenames and paths from the `masterK8s` and Arch workflow, rather than generic placeholders.

## A1. API server serving certificate

### On `masterK8s`

```bash
openssl genrsa -out /etc/kubernetes/pki/apiserver.key 4096
chmod 600 /etc/kubernetes/pki/apiserver.key
openssl rsa -in /etc/kubernetes/pki/apiserver.key -check -noout
```

CSR configuration: `/etc/kubernetes/pki/apiserver-csr.conf`

```ini
[ req ]
default_bits = 4096
prompt = no
default_md = sha256
distinguished_name = dn
req_extensions = v3_req

[ dn ]
CN = kube-apiserver

[ v3_req ]
basicConstraints = CA:FALSE
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names

[ alt_names ]
IP.1 = 100.76.110.9
IP.2 = 127.0.0.1
IP.3 = 10.96.0.1
DNS.1 = masterK8s
DNS.2 = kubernetes
DNS.3 = kubernetes.default
DNS.4 = kubernetes.default.svc
DNS.5 = kubernetes.default.svc.cluster.local
```

```bash
openssl req -new \
  -key /etc/kubernetes/pki/apiserver.key \
  -out /etc/kubernetes/pki/apiserver.csr \
  -config /etc/kubernetes/pki/apiserver-csr.conf

openssl req -in /etc/kubernetes/pki/apiserver.csr -noout -verify -subject

install -o alice -g alice -m 0644 \
  /etc/kubernetes/pki/apiserver.csr \
  /tmp/apiserver.csr
```

### On Arch — sign with the Kubernetes CA

```bash
scp alice@100.76.110.9:/tmp/apiserver.csr \
  ~/k8s-the-hardway/pki/
cd ~/k8s-the-hardway/pki

openssl x509 -req \
  -in apiserver.csr \
  -CA ca.crt \
  -CAkey ca.key \
  -CAcreateserial \
  -out apiserver.crt \
  -days 365 \
  -sha256 \
  -extfile <(cat <<'EOF'
basicConstraints = CA:FALSE
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names
[alt_names]
IP.1 = 100.76.110.9
IP.2 = 127.0.0.1
IP.3 = 10.96.0.1
DNS.1 = masterK8s
DNS.2 = kubernetes
DNS.3 = kubernetes.default
DNS.4 = kubernetes.default.svc
DNS.5 = kubernetes.default.svc.cluster.local
EOF
)

openssl verify -CAfile ca.crt apiserver.crt

scp ~/k8s-the-hardway/pki/apiserver.crt \
  alice@100.76.110.9:/tmp/
```

### Back on `masterK8s`

```bash
install -o root -g root -m 0644 \
  /tmp/apiserver.crt \
  /etc/kubernetes/pki/apiserver.crt

openssl x509 -in apiserver.crt -pubkey -noout |
openssl pkey -pubin -outform DER |
sha256sum

openssl pkey -in apiserver.key -pubout -outform DER |
sha256sum
```

## A2. API server etcd client certificate

### On `masterK8s`

```bash
openssl genrsa -out /etc/kubernetes/pki/apiserver-etcd-client.key 4096
chmod 600 /etc/kubernetes/pki/apiserver-etcd-client.key
openssl rsa -in /etc/kubernetes/pki/apiserver-etcd-client.key -check -noout
```

CSR configuration: `/etc/kubernetes/pki/apiserver-etcd-client.conf`

```ini
[ req ]
default_bits = 4096
prompt = no
default_md = sha256
distinguished_name = dn
req_extensions = v3_req

[ dn ]
CN = kube-apiserver-etcd-client

[ v3_req ]
basicConstraints = CA:FALSE
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = clientAuth
```

```bash
openssl req -new \
  -key /etc/kubernetes/pki/apiserver-etcd-client.key \
  -out /etc/kubernetes/pki/apiserver-etcd-client.csr \
  -config /etc/kubernetes/pki/apiserver-etcd-client.conf

openssl req -in /etc/kubernetes/pki/apiserver-etcd-client.csr \
  -noout -verify -subject

install -o alice -g alice -m 0644 \
  /etc/kubernetes/pki/apiserver-etcd-client.csr \
  /tmp/apiserver-etcd-client.csr
```

### On Arch — sign with the etcd CA

```bash
scp alice@100.76.110.9:/tmp/apiserver-etcd-client.csr \
  ~/k8s-the-hardway/pki/
cd ~/k8s-the-hardway/pki

openssl x509 -req \
  -in apiserver-etcd-client.csr \
  -CA etcd-ca.crt \
  -CAkey etcd-ca.key \
  -CAcreateserial \
  -out apiserver-etcd-client.crt \
  -days 365 \
  -sha256 \
  -extfile <(cat <<'EOF'
basicConstraints = CA:FALSE
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = clientAuth
EOF
)

openssl verify -CAfile etcd-ca.crt apiserver-etcd-client.crt

scp ~/k8s-the-hardway/pki/apiserver-etcd-client.crt \
  alice@100.76.110.9:/tmp/
```

### Back on `masterK8s`

```bash
install -o root -g root -m 0644 \
  /tmp/apiserver-etcd-client.crt \
  /etc/kubernetes/pki/apiserver-etcd-client.crt

openssl x509 -in apiserver-etcd-client.crt -pubkey -noout |
openssl pkey -pubin -outform DER |
sha256sum

openssl pkey -in apiserver-etcd-client.key -pubout -outform DER |
sha256sum

ls -l /etc/kubernetes/pki/apiserver-etcd-client.*
```

## A3. API server kubelet client certificate

### On `masterK8s`

```bash
openssl genrsa -out /etc/kubernetes/pki/apiserver-kubelet-client.key 4096
chmod 600 /etc/kubernetes/pki/apiserver-kubelet-client.key
openssl rsa -in /etc/kubernetes/pki/apiserver-kubelet-client.key -check -noout
```

CSR configuration: `/etc/kubernetes/pki/apiserver-kubelet-client.conf`

```ini
[ req ]
default_bits = 4096
prompt = no
default_md = sha256
distinguished_name = dn
req_extensions = v3_req

[ dn ]
CN = system:kube-apiserver
O = system:masters

[ v3_req ]
basicConstraints = CA:FALSE
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = clientAuth
```

```bash
openssl req -new \
  -key /etc/kubernetes/pki/apiserver-kubelet-client.key \
  -out /etc/kubernetes/pki/apiserver-kubelet-client.csr \
  -config /etc/kubernetes/pki/apiserver-kubelet-client.conf

openssl req -in /etc/kubernetes/pki/apiserver-kubelet-client.csr \
  -noout -verify -subject

install -o alice -g alice -m 0644 \
  /etc/kubernetes/pki/apiserver-kubelet-client.csr \
  /tmp/apiserver-kubelet-client.csr
```

### On Arch — sign with the Kubernetes CA

```bash
scp alice@100.76.110.9:/tmp/apiserver-kubelet-client.csr \
  ~/k8s-the-hardway/pki/
cd ~/k8s-the-hardway/pki

openssl x509 -req \
  -in apiserver-kubelet-client.csr \
  -CA ca.crt \
  -CAkey ca.key \
  -CAcreateserial \
  -out apiserver-kubelet-client.crt \
  -days 365 \
  -sha256 \
  -extfile <(cat <<'EOF'
basicConstraints = CA:FALSE
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = clientAuth
EOF
)

openssl verify -CAfile ca.crt apiserver-kubelet-client.crt

scp ~/k8s-the-hardway/pki/apiserver-kubelet-client.crt \
  alice@100.76.110.9:/tmp/
```

### Back on `masterK8s`

```bash
install -o root -g root -m 0644 \
  /tmp/apiserver-kubelet-client.crt \
  /etc/kubernetes/pki/apiserver-kubelet-client.crt

openssl x509 -in apiserver-kubelet-client.crt -pubkey -noout |
openssl pkey -pubin -outform DER |
sha256sum

openssl pkey -in apiserver-kubelet-client.key -pubout -outform DER |
sha256sum

ls -l /etc/kubernetes/pki/apiserver-kubelet-client.*
```

## A4. Front-proxy client certificate

### On `masterK8s`

```bash
openssl genrsa -out /etc/kubernetes/pki/front-proxy-client.key 4096
chmod 600 /etc/kubernetes/pki/front-proxy-client.key
openssl rsa -in /etc/kubernetes/pki/front-proxy-client.key -check -noout
```

CSR configuration: `/etc/kubernetes/pki/front-proxy-client.conf`

```ini
[ req ]
default_bits = 4096
prompt = no
default_md = sha256
distinguished_name = dn
req_extensions = v3_req

[ dn ]
CN = front-proxy-client

[ v3_req ]
basicConstraints = CA:FALSE
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = clientAuth
```

```bash
openssl req -new \
  -key /etc/kubernetes/pki/front-proxy-client.key \
  -out /etc/kubernetes/pki/front-proxy-client.csr \
  -config /etc/kubernetes/pki/front-proxy-client.conf

openssl req -in /etc/kubernetes/pki/front-proxy-client.csr \
  -noout -verify -subject

install -o alice -g alice -m 0644 \
  /etc/kubernetes/pki/front-proxy-client.csr \
  /tmp/front-proxy-client.csr
```

### On Arch — sign with the front-proxy CA

```bash
scp alice@100.76.110.9:/tmp/front-proxy-client.csr \
  ~/k8s-the-hardway/pki/
cd ~/k8s-the-hardway/pki

openssl x509 -req \
  -in front-proxy-client.csr \
  -CA front-proxy-ca.crt \
  -CAkey front-proxy-ca.key \
  -CAcreateserial \
  -out front-proxy-client.crt \
  -days 365 \
  -sha256 \
  -extfile <(cat <<'EOF'
basicConstraints = CA:FALSE
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = clientAuth
EOF
)

openssl verify -CAfile front-proxy-ca.crt front-proxy-client.crt

scp ~/k8s-the-hardway/pki/front-proxy-client.crt \
  alice@100.76.110.9:/tmp/
```

### Back on `masterK8s`

```bash
install -o root -g root -m 0644 \
  /tmp/front-proxy-client.crt \
  /etc/kubernetes/pki/front-proxy-client.crt

openssl x509 -in front-proxy-client.crt -pubkey -noout |
openssl pkey -pubin -outform DER |
sha256sum

openssl pkey -in front-proxy-client.key -pubout -outform DER |
sha256sum

ls -l /etc/kubernetes/pki/front-proxy-client.*
```

## A5. Controller manager client certificate

### On `masterK8s`

```bash
openssl genrsa -out /etc/kubernetes/pki/controller-manager.key 4096
chmod 600 /etc/kubernetes/pki/controller-manager.key
openssl rsa -in /etc/kubernetes/pki/controller-manager.key -check -noout
```

CSR configuration: `/etc/kubernetes/pki/controller-manager.conf`

```ini
[ req ]
default_bits = 4096
prompt = no
default_md = sha256
distinguished_name = dn
req_extensions = v3_req

[ dn ]
CN = system:kube-controller-manager

[ v3_req ]
basicConstraints = CA:FALSE
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = clientAuth
```

```bash
openssl req -new \
  -key /etc/kubernetes/pki/controller-manager.key \
  -out /etc/kubernetes/pki/controller-manager.csr \
  -config /etc/kubernetes/pki/controller-manager.conf

openssl req -in /etc/kubernetes/pki/controller-manager.csr \
  -noout -verify -subject

install -o alice -g alice -m 0644 \
  /etc/kubernetes/pki/controller-manager.csr \
  /tmp/controller-manager.csr
```

### On Arch — sign with the Kubernetes CA

```bash
scp alice@100.76.110.9:/tmp/controller-manager.csr \
  ~/k8s-the-hardway/pki/
cd ~/k8s-the-hardway/pki

openssl x509 -req \
  -in controller-manager.csr \
  -CA ca.crt \
  -CAkey ca.key \
  -CAcreateserial \
  -out controller-manager.crt \
  -days 365 \
  -sha256 \
  -extfile <(cat <<'EOF'
basicConstraints = CA:FALSE
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = clientAuth
EOF
)

openssl verify -CAfile ca.crt controller-manager.crt

scp ~/k8s-the-hardway/pki/controller-manager.crt \
  alice@100.76.110.9:/tmp/
```

### Back on `masterK8s`

```bash
install -o root -g root -m 0644 \
  /tmp/controller-manager.crt \
  /etc/kubernetes/pki/controller-manager.crt

openssl x509 -in controller-manager.crt -pubkey -noout |
openssl pkey -pubin -outform DER |
sha256sum

openssl pkey -in controller-manager.key -pubout -outform DER |
sha256sum

ls -l /etc/kubernetes/pki/controller-manager.*
```

## A6. Scheduler client certificate

### On `masterK8s`

```bash
openssl genrsa -out /etc/kubernetes/pki/scheduler.key 4096
chmod 600 /etc/kubernetes/pki/scheduler.key
openssl rsa -in /etc/kubernetes/pki/scheduler.key -check -noout
```

CSR configuration: `/etc/kubernetes/pki/scheduler.conf`

```ini
[ req ]
default_bits = 4096
prompt = no
default_md = sha256
distinguished_name = dn
req_extensions = v3_req

[ dn ]
CN = system:kube-scheduler

[ v3_req ]
basicConstraints = CA:FALSE
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = clientAuth
```

```bash
openssl req -new \
  -key /etc/kubernetes/pki/scheduler.key \
  -out /etc/kubernetes/pki/scheduler.csr \
  -config /etc/kubernetes/pki/scheduler.conf

openssl req -in /etc/kubernetes/pki/scheduler.csr \
  -noout -verify -subject

install -o alice -g alice -m 0644 \
  /etc/kubernetes/pki/scheduler.csr \
  /tmp/scheduler.csr
```

### On Arch — sign with the Kubernetes CA

```bash
scp alice@100.76.110.9:/tmp/scheduler.csr \
  ~/k8s-the-hardway/pki/
cd ~/k8s-the-hardway/pki

openssl x509 -req \
  -in scheduler.csr \
  -CA ca.crt \
  -CAkey ca.key \
  -CAcreateserial \
  -out scheduler.crt \
  -days 365 \
  -sha256 \
  -extfile <(cat <<'EOF'
basicConstraints = CA:FALSE
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = clientAuth
EOF
)

openssl verify -CAfile ca.crt scheduler.crt

scp ~/k8s-the-hardway/pki/scheduler.crt \
  alice@100.76.110.9:/tmp/
```

### Back on `masterK8s`

```bash
install -o root -g root -m 0644 \
  /tmp/scheduler.crt \
  /etc/kubernetes/pki/scheduler.crt

openssl x509 -in scheduler.crt -pubkey -noout |
openssl pkey -pubin -outform DER |
sha256sum

openssl pkey -in scheduler.key -pubout -outform DER |
sha256sum

ls -l /etc/kubernetes/pki/scheduler.*
```

## A7. Administrator client certificate

### On `masterK8s`

```bash
openssl genrsa -out /etc/kubernetes/pki/admin.key 4096
chmod 600 /etc/kubernetes/pki/admin.key
openssl rsa -in /etc/kubernetes/pki/admin.key -check -noout
```

CSR configuration: `/etc/kubernetes/pki/admin.conf`

```ini
[ req ]
default_bits = 4096
prompt = no
default_md = sha256
distinguished_name = dn
req_extensions = v3_req

[ dn ]
CN = admin
O = system:masters

[ v3_req ]
basicConstraints = CA:FALSE
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = clientAuth
```

```bash
openssl req -new \
  -key /etc/kubernetes/pki/admin.key \
  -out /etc/kubernetes/pki/admin.csr \
  -config /etc/kubernetes/pki/admin.conf

openssl req -in /etc/kubernetes/pki/admin.csr \
  -noout -verify -subject

install -o alice -g alice -m 0644 \
  /etc/kubernetes/pki/admin.csr \
  /tmp/admin.csr
```

### On Arch — sign with the Kubernetes CA

```bash
scp alice@100.76.110.9:/tmp/admin.csr \
  ~/k8s-the-hardway/pki/
cd ~/k8s-the-hardway/pki

openssl x509 -req \
  -in admin.csr \
  -CA ca.crt \
  -CAkey ca.key \
  -CAcreateserial \
  -out admin.crt \
  -days 365 \
  -sha256 \
  -extfile <(cat <<'EOF'
basicConstraints = CA:FALSE
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = clientAuth
EOF
)

openssl verify -CAfile ca.crt admin.crt

scp ~/k8s-the-hardway/pki/admin.crt \
  alice@100.76.110.9:/tmp/
```

### Back on `masterK8s`

```bash
install -o root -g root -m 0644 \
  /tmp/admin.crt \
  /etc/kubernetes/pki/admin.crt

openssl x509 -in admin.crt -pubkey -noout |
openssl pkey -pubin -outform DER |
sha256sum

openssl pkey -in admin.key -pubout -outform DER |
sha256sum

ls -l /etc/kubernetes/pki/admin.*
```

## A8. ServiceAccount signing key pair

This part **is included** in the completed work. ServiceAccount tokens are JWTs; these are not X.509 certificates and there is no CSR or CA-signing step.

### On `masterK8s`

```bash
openssl genrsa -out /etc/kubernetes/pki/sa.key 4096
chmod 600 /etc/kubernetes/pki/sa.key

openssl rsa \
  -in /etc/kubernetes/pki/sa.key \
  -pubout \
  -out /etc/kubernetes/pki/sa.pub

ls -l /etc/kubernetes/pki/sa.*

openssl pkey -in sa.key -pubout -outform DER |
sha256sum

openssl pkey -pubin -in sa.pub -outform DER |
sha256sum
```

The two SHA-256 hashes were observed to match:

```text
911f73ca339ee28706836b40514f0b472f899b323d34ae9b464b0ccc80f17491
```

## A9. Final inventory commands

On `masterK8s`:

```bash
ls -lah /etc/kubernetes/pki/

find /etc/kubernetes/pki/ -maxdepth 1 -type f \
  -printf '%f\n' | sort
```


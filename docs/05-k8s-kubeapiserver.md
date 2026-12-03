# 05 --- Kubernetes API Server

This document records the API server configuration completed on
`masterK8s`: design decisions, the systemd unit, flag explanations,
startup, and successful API checks. Each verification is recorded once.
PKI checks completed in earlier phases are referenced rather than
repeated.

## 1. Environment and design

  Item                            Value
  ------------------------------- ---------------------------------
  Host                            `masterK8s`
  Kubernetes version              `v1.37.1`
  Binary                          `/usr/local/bin/kube-apiserver`
  API endpoint                    `https://100.76.110.9:6443`
  Network interface               `tailscale0`
  Tailscale address               `100.76.110.9/32`
  Service CIDR                    `10.96.0.0/12`
  Default Kubernetes Service IP   `10.96.0.1`
  etcd endpoint                   `https://127.0.0.1:2379`
  PKI directory                   `/etc/kubernetes/pki/`

The API server listens on the control-plane node's Tailscale address,
rather than all network interfaces. It advertises the same address so
cluster members use the reachable Tailscale endpoint.

The API server connects to the local etcd instance over HTTPS with a
dedicated etcd client certificate. Kubernetes clients are authenticated
using certificates signed by the Kubernetes CA. Authorization uses the
Node and RBAC authorizers.

## 2. Prerequisites completed

Before starting the API server:

-   Kubernetes v1.37.1 binaries were installed; `kube-apiserver` is
    `/usr/local/bin/kube-apiserver`.
-   etcd v3.7.4 was installed and configured as a single-member local
    instance listening on `https://127.0.0.1:2379`.
-   etcd was enabled at boot and its authenticated health check
    succeeded.
-   The API server serving certificate and private key were created and
    installed.
-   The API server etcd client certificate and key were created and
    verified against the etcd CA.
-   The API server kubelet client certificate and key were created. Its
    certificate identity is `system:kube-apiserver`, in
    `system:masters`.
-   The front-proxy client certificate and key were created and verified
    against the front-proxy CA.
-   The ServiceAccount signing key pair (`sa.key`, `sa.pub`) was created
    and its public/private key match was checked.
-   The Kubernetes CA, etcd CA, and front-proxy CA public certificates
    are installed under `/etc/kubernetes/pki/`.

Certificate/key matching, SANs, CA-chain validation, and relevant file
permissions were checked during the PKI and etcd phases. Those checks
are not repeated here.

  -----------------------------------------------------------------------
  Purpose                             Files
  ----------------------------------- -----------------------------------
  HTTPS serving identity              `apiserver.crt`, `apiserver.key`

  Trust Kubernetes client             `ca.crt`
  certificates                        

  Authenticate to etcd                `apiserver-etcd-client.crt`,
                                      `apiserver-etcd-client.key`,
                                      `etcd-ca.crt`

  Authenticate to kubelets            `apiserver-kubelet-client.crt`,
                                      `apiserver-kubelet-client.key`

  ServiceAccount token signing and    `sa.key`, `sa.pub`
  verification                        

  Front-proxy authentication          `front-proxy-ca.crt`,
                                      `front-proxy-client.crt`,
                                      `front-proxy-client.key`
  -----------------------------------------------------------------------

Private keys remain protected on the control-plane host. CA private keys
remain on the PKI workstation and are not installed on Kubernetes nodes.

## 3. API server systemd unit

The API server is managed by systemd using explicit command-line flags
rather than a separate API server YAML configuration file.

File: `/etc/systemd/system/kube-apiserver.service`

``` ini
[Unit]
Description=Kubernetes API Server
Documentation=https://kubernetes.io/docs/reference/command-line-tools-reference/kube-apiserver/
Wants=network-online.target
After=network-online.target tailscaled.service etcd.service
Requires=tailscaled.service etcd.service

[Service]
Type=exec
ExecStartPre=/bin/sh -c 'ip -4 addr show dev tailscale0 | grep -q "100.76.110.9/32"'
ExecStart=/usr/local/bin/kube-apiserver \
  --bind-address=100.76.110.9 \
  --advertise-address=100.76.110.9 \
  --secure-port=6443 \
  --service-cluster-ip-range=10.96.0.0/12 \
  --etcd-servers=https://127.0.0.1:2379 \
  --etcd-cafile=/etc/kubernetes/pki/etcd-ca.crt \
  --etcd-certfile=/etc/kubernetes/pki/apiserver-etcd-client.crt \
  --etcd-keyfile=/etc/kubernetes/pki/apiserver-etcd-client.key \
  --client-ca-file=/etc/kubernetes/pki/ca.crt \
  --anonymous-auth=false \
  --authorization-mode=Node,RBAC \
  --enable-admission-plugins=NodeRestriction \
  --tls-cert-file=/etc/kubernetes/pki/apiserver.crt \
  --tls-private-key-file=/etc/kubernetes/pki/apiserver.key \
  --kubelet-client-certificate=/etc/kubernetes/pki/apiserver-kubelet-client.crt \
  --kubelet-client-key=/etc/kubernetes/pki/apiserver-kubelet-client.key \
  --service-account-issuer=https://kubernetes.default.svc.cluster.local \
  --service-account-signing-key-file=/etc/kubernetes/pki/sa.key \
  --service-account-key-file=/etc/kubernetes/pki/sa.pub \
  --requestheader-client-ca-file=/etc/kubernetes/pki/front-proxy-ca.crt \
  --requestheader-allowed-names=front-proxy-client \
  --requestheader-username-headers=X-Remote-User \
  --requestheader-group-headers=X-Remote-Group \
  --requestheader-extra-headers-prefix=X-Remote-Extra- \
  --proxy-client-cert-file=/etc/kubernetes/pki/front-proxy-client.crt \
  --proxy-client-key-file=/etc/kubernetes/pki/front-proxy-client.key \
  --profiling=false

Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### systemd behavior

-   `Wants=network-online.target` and `After=network-online.target`
    request network-online ordering.
-   `After=... tailscaled.service etcd.service` orders API server
    startup after Tailscale and etcd.
-   `Requires=tailscaled.service etcd.service` makes those services
    required dependencies.
-   `ExecStartPre` checks that `100.76.110.9/32` is assigned to
    `tailscale0`. It exits successfully only when the expected address
    is present.
-   `Type=exec` tells systemd startup has progressed once the process
    has been successfully executed. It does not mean the API server has
    passed its own readiness checks; `/readyz` is used for that.
-   `Restart=on-failure` and `RestartSec=5` ask systemd to restart the
    process after a failure, with a five-second delay.
-   `WantedBy=multi-user.target` allows the service to be enabled for
    normal multi-user boot.

Systemd syntax verification checks unit-file structure. It does not
prove Kubernetes flags, certificates, or runtime dependencies are
correct; those were checked separately.

### Why `ExecStart` lines end with backslashes

In a systemd unit, the backslash continues the `ExecStart` command onto
the next line. If one is missing, the following flag can be interpreted
as an invalid systemd directive instead of an argument to
`kube-apiserver`. A missing continuation was detected and corrected
during unit verification.

## 4. Flag explanations

### Network and Service addressing

  ------------------------------------------------------------------------------
  Flag                           Configured value        Purpose
  ------------------------------ ----------------------- -----------------------
  `--bind-address`               `100.76.110.9`          Local IP address on
                                                         which the API server
                                                         listens. This is the
                                                         Tailscale address, not
                                                         `0.0.0.0`.

  `--advertise-address`          `100.76.110.9`          Address advertised to
                                                         cluster members as the
                                                         API server endpoint.

  `--secure-port`                `6443`                  HTTPS port for
                                                         authenticated and
                                                         authorized API
                                                         requests.

  `--service-cluster-ip-range`   `10.96.0.0/12`          CIDR from which
                                                         Kubernetes Service
                                                         ClusterIPs are
                                                         allocated. The default
                                                         `kubernetes` Service
                                                         was allocated
                                                         `10.96.0.1`.
  ------------------------------------------------------------------------------

`bind-address` controls the local listening interface.
`advertise-address` tells cluster members which address to contact. They
are deliberately the same because this cluster's API endpoint is
intended to be reachable through Tailscale.

### etcd connectivity

  -----------------------------------------------------------------------------
  Flag                    Configured value              Purpose
  ----------------------- ----------------------------- -----------------------
  `--etcd-servers`        `https://127.0.0.1:2379`      etcd endpoint used by
                                                        the API server.

  `--etcd-cafile`         `etcd-ca.crt`                 CA used to verify the
                                                        etcd server
                                                        certificate.

  `--etcd-certfile`       `apiserver-etcd-client.crt`   API server's client
                                                        certificate for etcd.

  `--etcd-keyfile`        `apiserver-etcd-client.key`   Private key matching
                                                        that client
                                                        certificate.
  -----------------------------------------------------------------------------

The API server is an etcd client. HTTPS plus client-certificate
authentication protects this connection. The etcd server is configured
to require client certificates.

### Client authentication and authorization

  ------------------------------------------------------------------------
  Flag                     Configured value        Purpose
  ------------------------ ----------------------- -----------------------
  `--client-ca-file`       `ca.crt`                CA used to authenticate
                                                   clients presenting
                                                   Kubernetes client
                                                   certificates.

  `--anonymous-auth`       `false`                 Disables anonymous
                                                   requests to the secure
                                                   API endpoint. Requests
                                                   without accepted
                                                   credentials receive
                                                   `401 Unauthorized`.

  `--authorization-mode`   `Node,RBAC`             Enables the Node
                                                   authorizer followed by
                                                   RBAC authorization.
  ------------------------------------------------------------------------

Authentication answers **who is making the request**. Authorization
answers **whether that identity may perform the requested action**. The
Node authorizer handles permissions associated with kubelet identities;
RBAC evaluates role and role-binding permissions.

### Admission control

`--enable-admission-plugins=NodeRestriction` enables NodeRestriction in
addition to the API server's default enabled admission plugins.
Admission control runs after authentication and authorization and can
validate or modify API requests before objects are persisted.
NodeRestriction limits what a kubelet identity can modify on Node and
Pod objects.

This flag does not replace the default admission plugin list.

### API server HTTPS serving identity

  --------------------------------------------------------------------------
  Flag                       Configured value        Purpose
  -------------------------- ----------------------- -----------------------
  `--tls-cert-file`          `apiserver.crt`         Certificate presented
                                                     by the API server to
                                                     HTTPS clients.

  `--tls-private-key-file`   `apiserver.key`         Matching private key
                                                     used by the API server.
  --------------------------------------------------------------------------

Clients trust the server by validating its certificate against the
Kubernetes CA and connecting using a hostname or IP address present in
the certificate SANs.

### API server to kubelet client identity

  -----------------------------------------------------------------------------------------
  Flag                             Configured value                 Purpose
  -------------------------------- -------------------------------- -----------------------
  `--kubelet-client-certificate`   `apiserver-kubelet-client.crt`   Client certificate
                                                                    presented by the API
                                                                    server when it connects
                                                                    to kubelets.

  `--kubelet-client-key`           `apiserver-kubelet-client.key`   Matching private key.
  -----------------------------------------------------------------------------------------

This identity is used for API-server-to-kubelet operations such as
retrieving logs and streaming connections for exec or attach.

The API server's trust configuration for **kubelet serving
certificates** is separate. `--kubelet-certificate-authority` has
intentionally not been set yet; it will be configured after the worker
kubelet serving certificate is issued and the relevant CA trust is
established.

### ServiceAccount token signing

  ---------------------------------------------------------------------------------------------------------------
  Flag                                   Configured value                                 Purpose
  -------------------------------------- ------------------------------------------------ -----------------------
  `--service-account-issuer`             `https://kubernetes.default.svc.cluster.local`   Issuer identifier
                                                                                          written into
                                                                                          ServiceAccount tokens.

  `--service-account-signing-key-file`   `sa.key`                                         Private key used to
                                                                                          sign ServiceAccount
                                                                                          tokens.

  `--service-account-key-file`           `sa.pub`                                         Public key used to
                                                                                          verify ServiceAccount
                                                                                          tokens.
  ---------------------------------------------------------------------------------------------------------------

ServiceAccount tokens are JWTs, not X.509 client certificates. The API
server signs tokens using the private key and validates them using the
public key.

`--api-audiences` was not explicitly set. When
`--service-account-issuer` is configured and no separate audience is
specified, the issuer becomes the default audience.

The issuer URL is configured as the cluster's Kubernetes Service DNS
name. Publishing OIDC discovery documents at that URL is a separate
discovery concern and was not configured in this startup phase.

### Front-proxy and aggregation

  -------------------------------------------------------------------------------------------
  Flag                                     Configured value           Purpose
  ---------------------------------------- -------------------------- -----------------------
  `--requestheader-client-ca-file`         `front-proxy-ca.crt`       CA used to verify
                                                                      certificates of trusted
                                                                      request-header proxy
                                                                      clients.

  `--requestheader-allowed-names`          `front-proxy-client`       Permitted client
                                                                      certificate Common
                                                                      Name.

  `--requestheader-username-headers`       `X-Remote-User`            Header carrying the
                                                                      proxied username.

  `--requestheader-group-headers`          `X-Remote-Group`           Header carrying proxied
                                                                      group membership.

  `--requestheader-extra-headers-prefix`   `X-Remote-Extra-`          Prefix for additional
                                                                      proxied identity
                                                                      headers.

  `--proxy-client-cert-file`               `front-proxy-client.crt`   Client certificate used
                                                                      by the API server for
                                                                      proxy/aggregation
                                                                      calls.

  `--proxy-client-key-file`                `front-proxy-client.key`   Matching private key.
  -------------------------------------------------------------------------------------------

This supports the API aggregation/request-header trust mechanism. The
front-proxy CA is deliberately separate from the main Kubernetes CA.

### Profiling

`--profiling=false` disables the API server's profiling web endpoints.
Profiling is not required for the cluster's current operation.

## 5. Validate and start the service

### systemd syntax check

``` bash
systemd-analyze verify /etc/systemd/system/kube-apiserver.service
```

The only reported warning was unrelated to this unit:

``` text
/usr/lib/systemd/system/system-xfs_scrub.slice:15:
Support for option CPUAccounting= has been removed and it is ignored
```

No kube-apiserver unit errors were reported.

### Reload, enable, and start

``` bash
systemctl daemon-reload
systemctl enable --now kube-apiserver
```

-   `daemon-reload` makes systemd reread unit files.
-   `enable` configures the service to start during normal boot.
-   `--now` starts it immediately.

### Startup result

Command:

``` bash
systemctl status kube-apiserver --no-pager -l
```

Observed:

``` text
Loaded: loaded (/etc/systemd/system/kube-apiserver.service; enabled; preset: enabled)
Active: active (running)
ExecStartPre: ... status=0/SUCCESS
Main PID: 86756 (kube-apiserver)
Memory: 184.1M (peak: 184.1M)
```

Startup logs included:

``` text
all system priority classes are created successfully or already exist.
allocated clusterIPs service="default/kubernetes" clusterIPs={"IPv4":"10.96.0.1"}
Resetting endpoints for master service "kubernetes" to [100.76.110.9]
```

These messages show that the API server initialized internal
controllers, allocated the default Kubernetes Service IP, and set its
endpoint to the Tailscale address.

## 6. Authenticated health and API checks

Because `--anonymous-auth=false` is configured, unauthenticated `curl`
requests to health endpoints returned `401 Unauthorized`. This was
expected behavior, not an API server failure.

The successful checks used the admin client certificate and the
Kubernetes CA to validate the API server certificate.

### Liveness

``` bash
curl \
  --cacert /etc/kubernetes/pki/ca.crt \
  --cert /etc/kubernetes/pki/admin.crt \
  --key /etc/kubernetes/pki/admin.key \
  https://100.76.110.9:6443/livez
```

Observed response:

``` text
ok
```

### Readiness

``` bash
curl \
  --cacert /etc/kubernetes/pki/ca.crt \
  --cert /etc/kubernetes/pki/admin.crt \
  --key /etc/kubernetes/pki/admin.key \
  https://100.76.110.9:6443/readyz
```

Observed response:

``` text
ok
```

`--cacert` validates the API server's serving certificate against the
Kubernetes CA. `--cert` and `--key` present the admin client identity.
This avoids the insecure `-k` option and proves that server-side TLS
validation and client-certificate authentication work.

### Kubernetes API version

``` bash
curl \
  --cacert /etc/kubernetes/pki/ca.crt \
  --cert /etc/kubernetes/pki/admin.crt \
  --key /etc/kubernetes/pki/admin.key \
  https://100.76.110.9:6443/version
```

Observed response included:

``` json
{
  "major": "1",
  "minor": "37",
  "gitVersion": "v1.37.1",
  "platform": "linux/amd64"
}
```

This confirms an authenticated client can query the Kubernetes API and
that the running server reports version `v1.37.1`.

## 7. Current status and intentionally deferred work

### Completed in this phase

-   API server systemd unit created and syntax-checked.
-   API server enabled and running.
-   Tailscale binding and advertised endpoint active.
-   etcd TLS client connection configured.
-   Kubernetes client-certificate authentication configured.
-   Anonymous authentication disabled.
-   Node and RBAC authorization configured.
-   NodeRestriction admission plugin enabled in addition to defaults.
-   API server serving TLS configured.
-   API-server-to-kubelet client identity configured.
-   ServiceAccount signing and verification configured.
-   Front-proxy/request-header authentication configured.
-   Profiling disabled.
-   Authenticated `/livez`, `/readyz`, and `/version` requests
    succeeded.

### Deliberately not completed in this phase

-   `--kubelet-certificate-authority`: deferred until worker kubelet
    serving certificates are configured.
-   Controller-manager kubeconfig and systemd service.
-   Scheduler kubeconfig and systemd service.
-   Admin kubeconfig (`admin.kubeconfig`): `admin.conf` in the PKI
    directory is an OpenSSL CSR configuration file, not a kubectl
    kubeconfig.
-   Worker node configuration and cluster networking/CNI.

`kubectl` is installed on `masterK8s`:

``` text
/usr/local/bin/kubectl
Client Version: v1.37.1
Kustomize Version: v5.8.1
```

The next task is to create the admin kubeconfig using `kubectl config`
commands. It will store the API endpoint and client certificate
credentials so `kubectl` can access the cluster without repeating the
`curl` certificate arguments.

## 8. Useful operational commands

These are operational commands, not a repeated verification checklist:

``` bash
# Service status
systemctl status kube-apiserver --no-pager -l

# Follow API server logs
journalctl -u kube-apiserver -f

# Recent API server logs
journalctl -u kube-apiserver -n 100 --no-pager

# Restart after an intentional unit/configuration change
systemctl restart kube-apiserver

# Stop the service
systemctl stop kube-apiserver

# Check whether it starts automatically at boot
systemctl is-enabled kube-apiserver
```

Keep the API server private keys and admin private key protected. Do not
paste private key contents into notes, chat, or source control.

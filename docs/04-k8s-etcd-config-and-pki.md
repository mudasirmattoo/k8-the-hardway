# 04 --- Kubernetes etcd Configuration and PKI

**File:** `04-k8s-etcd-config-and-pki.md`\
**Date:** 3 December 2026\
**Host:** `masterK8s`\
**etcd version:** `3.7.4`\
**Topology:** Single-member etcd for a learning cluster

------------------------------------------------------------------------

## 1. Scope and status

This document records the etcd installation, PKI, TLS configuration,
systemd setup, and health checks completed on `masterK8s`.

It also records the API server's etcd client certificate, which will be
used later when configuring `kube-apiserver`.

**Current status:** - etcd `3.7.4` binaries installed. - Dedicated
`etcd` system user and data directory created. - etcd server and
health-check client certificates installed. - etcd client traffic
secured with TLS and mandatory client-certificate authentication. -
Single-member etcd service started, health-checked, and enabled at
boot. - API server's etcd client certificate verified against the etcd
CA. - The Kubernetes API server has **not** yet been configured or
started.

This is a learning-cluster configuration, not a production
high-availability design.

## 2. Cluster and endpoint decisions

  Setting                      Value
  ---------------------------- ------------------------------------
  Control-plane host           `masterK8s`
  Control-plane Tailscale IP   `100.76.110.9`
  etcd client listener         `https://127.0.0.1:2379`
  etcd peer listener           `http://127.0.0.1:2380`
  etcd data directory          `/var/lib/etcd`
  etcd configuration           `/etc/etcd/etcd.yaml`
  etcd TLS files               `/etc/etcd/`
  etcd systemd unit            `/etc/systemd/system/etcd.service`
  etcd version                 `3.7.4`

### Why loopback for the client listener?

The API server and etcd run on the same machine. The API server can
therefore connect to etcd through `127.0.0.1`, without exposing port
`2379` on the Tailscale interface.

Remote etcd administration is not required for this design. An
administrator can use a controlled SSH session or tunnel if remote
access is needed later.

### Single-member topology

This setup uses one etcd member on `masterK8s`. It is suitable for
learning and a small lab, but it is **not highly available**. If this
host or its etcd data directory becomes unavailable, the cluster loses
access to its backing store.

The peer listener is bound to loopback and uses HTTP in this
single-member lab configuration. Do not expose port `2380` to other
machines. For a multi-member or production etcd deployment, design peer
networking and peer TLS deliberately; do not copy this peer
configuration unchanged.

## 3. PKI design

The etcd CA was created on the Arch Linux PKI workstation. Its private
key remains there.

  ------------------------------------------------------------------------------------------------------------
  Credential                      Location on `masterK8s`                              Issuer / role
  ------------------------------- ---------------------------------------------------- -----------------------
  `etcd-ca.crt`                   `/etc/kubernetes/pki/etcd-ca.crt`, copied to         Public etcd CA
                                  `/etc/etcd/etcd-ca.crt`                              certificate

  `etcd-server.crt`               `/etc/kubernetes/pki/etcd-server.crt`, copied to     etcd server identity;
                                  `/etc/etcd/etcd-server.crt`                          signed by etcd CA

  `etcd-server.key`               `/etc/kubernetes/pki/etcd-server.key`, copied to     etcd server private key
                                  `/etc/etcd/etcd-server.key`                          

  `etcd-healthcheck-client.crt`   `/etc/kubernetes/pki/etcd-healthcheck-client.crt`,   Client identity for
                                  copied to `/etc/etcd/etcd-healthcheck-client.crt`    authenticated checks;
                                                                                       signed by etcd CA

  `etcd-healthcheck-client.key`   `/etc/kubernetes/pki/etcd-healthcheck-client.key`,   Health-check client
                                  copied to `/etc/etcd/etcd-healthcheck-client.key`    private key

  `apiserver-etcd-client.crt`     `/etc/kubernetes/pki/apiserver-etcd-client.crt`      API server's etcd
                                                                                       client identity; signed
                                                                                       by etcd CA

  `apiserver-etcd-client.key`     `/etc/kubernetes/pki/apiserver-etcd-client.key`      API server's etcd
                                                                                       client private key
  ------------------------------------------------------------------------------------------------------------

**Trust boundary:** `etcd-ca.key` must remain on the Arch PKI
workstation. Only `etcd-ca.crt` is distributed to `masterK8s`. Never
copy the CA private key to the control-plane host.

### Certificate identities

The etcd server certificate was created with: - Subject:
`CN=etcd-server` - Extended Key Usage: `serverAuth` - SAN IPs:
`127.0.0.1`, `100.76.110.9` - SAN DNS names: `localhost`, `masterK8s`

The health-check client certificate was created with: - Subject:
`CN=etcd-healthcheck-client` - Extended Key Usage: `clientAuth` - No SAN
was requested for this client identity.

The API server's etcd client certificate has: - Subject:
`CN=kube-apiserver-etcd-client` - Extended Key Usage: `clientAuth` -
Issuer: etcd CA

## 4. Install etcd binaries

### 4.1 Confirm architecture

On `masterK8s`:

``` bash
dpkg --print-architecture
```

Observed result:

``` text
amd64
```

### 4.2 Download and extract etcd 3.7.4

``` bash
ETCD_VER=v3.7.4

curl -fL \
  "https://github.com/etcd-io/etcd/releases/download/${ETCD_VER}/etcd-${ETCD_VER}-linux-amd64.tar.gz" \
  -o "/tmp/etcd-${ETCD_VER}-linux-amd64.tar.gz"

mkdir -p /tmp/etcd-install

tar -xzf "/tmp/etcd-${ETCD_VER}-linux-amd64.tar.gz" \
  -C /tmp/etcd-install \
  --strip-components=1 \
  --no-same-owner
```

Option notes: - `curl -f` fails on HTTP errors. - `curl -L` follows
redirects. - `curl -o` writes to the named archive. - `tar -xzf`
extracts a gzip-compressed tar archive. - `-C` selects the extraction
directory. - `--strip-components=1` removes the archive's top-level
directory. - `--no-same-owner` avoids restoring archive ownership.

### 4.3 Verify extracted binaries

``` bash
/tmp/etcd-install/etcd --version
/tmp/etcd-install/etcdctl version
/tmp/etcd-install/etcdutl version
```

Observed versions:

``` text
etcd Version: 3.7.4
Git SHA: 2e8a5c9
Go Version: go1.26.11
Go OS/Arch: linux/amd64
etcdctl version: 3.7.4
API version: 3.7
etcdutl version: 3.7.4
API version: 3.7
```

### 4.4 Install binaries in `/usr/local/bin`

``` bash
install -o root -g root -m 0755 \
  /tmp/etcd-install/etcd \
  /usr/local/bin/etcd

install -o root -g root -m 0755 \
  /tmp/etcd-install/etcdctl \
  /usr/local/bin/etcdctl

install -o root -g root -m 0755 \
  /tmp/etcd-install/etcdutl \
  /usr/local/bin/etcdutl
```

Verify after installation:

``` bash
etcd --version
etcdctl version
etcdutl version
```

Observed result: all three report version `3.7.4`.

`install` copies a file while setting its owner, group, and mode: -
`-o root`: set owner to root. - `-g root`: set group to root. -
`-m 0755`: set executable permissions.

`0755 = rwxr-xr-x`: owner can read, write, and execute; group and others
can read and execute.

## 5. Create the etcd service account and directories

### 5.1 Create a non-login system user

``` bash
useradd --system \
  --home-dir /var/lib/etcd \
  --shell /usr/sbin/nologin \
  --user-group etcd
```

Observed account:

``` text
uid=999(etcd) gid=985(etcd) groups=985(etcd)
```

This creates a system account and matching group named `etcd`. The
`nologin` shell prevents interactive login.

### 5.2 Create the data directory

``` bash
install -d -o etcd -g etcd -m 0700 /var/lib/etcd
```

Observed directory:

``` text
drwx------ 2 etcd etcd ... /var/lib/etcd/
```

`0700 = rwx------`: only the `etcd` user can read, write, or traverse
the directory.

### 5.3 Create the configuration directory

``` bash
install -d -o root -g root -m 0755 /etc/etcd
```

Observed directory:

``` text
drwxr-xr-x 2 root root ... /etc/etcd
```

`0755 = rwxr-xr-x`: root can modify the directory; other users can read
and traverse it.

## 6. Generate and install etcd certificates

The private keys were generated on `masterK8s`. CSRs were copied to the
Arch PKI workstation for signing with the etcd CA. Signed certificates
were then copied back to `masterK8s`.

### 6.1 etcd server private key and CSR

On `masterK8s`:

``` bash
openssl genrsa \
  -out /etc/kubernetes/pki/etcd-server.key 4096

chmod 600 /etc/kubernetes/pki/etcd-server.key

openssl rsa \
  -in /etc/kubernetes/pki/etcd-server.key \
  -check -noout
```

`0600 = rw-------`: only the owner can read and write the private key.

CSR configuration: `/etc/kubernetes/pki/etcd-server.conf`

``` ini
[ req ]
default_bits = 4096
prompt = no
default_md = sha256
distinguished_name = dn
req_extensions = v3_req

[ dn ]
CN = etcd-server

[ v3_req ]
basicConstraints = CA:FALSE
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = serverAuth
subjectAltName = @alt_names

[ alt_names ]
IP.1 = 127.0.0.1
IP.2 = 100.76.110.9
DNS.1 = localhost
DNS.2 = masterK8s
```

Create and inspect the CSR:

``` bash
openssl req -new \
  -key /etc/kubernetes/pki/etcd-server.key \
  -out /etc/kubernetes/pki/etcd-server.csr \
  -config /etc/kubernetes/pki/etcd-server.conf

openssl req -in /etc/kubernetes/pki/etcd-server.csr \
  -noout -verify -subject
```

Prepare the CSR for transfer:

``` bash
install -o alice -g alice -m 0644 \
  /etc/kubernetes/pki/etcd-server.csr \
  /tmp/etcd-server.csr
```

`0644 = rw-r--r--`: root can write; all users can read. The CSR contains
the public key and requested identity, not the private key.

From the Arch workstation, copy the CSR:

``` bash
scp alice@100.76.110.9:/tmp/etcd-server.csr \
  ~/k8s-the-hardway/pki/
```

Sign it on Arch with `etcd-ca.crt` and `etcd-ca.key`, preserving the
requested SANs and `serverAuth` usage. Verify the result on Arch:

``` bash
openssl verify -CAfile etcd-ca.crt etcd-server.crt
```

Copy the signed certificate back to `masterK8s`:

``` bash
scp ~/k8s-the-hardway/pki/etcd-server.crt \
  alice@100.76.110.9:/tmp/
```

Install on `masterK8s`:

``` bash
install -o root -g root -m 0644 \
  /tmp/etcd-server.crt \
  /etc/kubernetes/pki/etcd-server.crt
```

### 6.2 etcd health-check client private key and CSR

On `masterK8s`:

``` bash
openssl genrsa \
  -out /etc/kubernetes/pki/etcd-healthcheck-client.key 4096

chmod 600 /etc/kubernetes/pki/etcd-healthcheck-client.key

openssl rsa \
  -in /etc/kubernetes/pki/etcd-healthcheck-client.key \
  -check -noout
```

CSR configuration: `/etc/kubernetes/pki/etcd-healthcheck-client.conf`

``` ini
[ req ]
default_bits = 4096
prompt = no
default_md = sha256
distinguished_name = dn
req_extensions = v3_req

[ dn ]
CN = etcd-healthcheck-client

[ v3_req ]
basicConstraints = CA:FALSE
keyUsage = critical, digitalSignature, keyEncipherment
extendedKeyUsage = clientAuth
```

Create and inspect the CSR:

``` bash
openssl req -new \
  -key /etc/kubernetes/pki/etcd-healthcheck-client.key \
  -out /etc/kubernetes/pki/etcd-healthcheck-client.csr \
  -config /etc/kubernetes/pki/etcd-healthcheck-client.conf

openssl req -in /etc/kubernetes/pki/etcd-healthcheck-client.csr \
  -noout -verify -subject
```

Prepare and transfer the CSR:

``` bash
install -o alice -g alice -m 0644 \
  /etc/kubernetes/pki/etcd-healthcheck-client.csr \
  /tmp/etcd-healthcheck-client.csr
```

On Arch:

``` bash
scp alice@100.76.110.9:/tmp/etcd-healthcheck-client.csr \
  ~/k8s-the-hardway/pki/
```

Sign it with the etcd CA using `clientAuth`, verify it, and copy it
back:

``` bash
openssl verify \
  -CAfile etcd-ca.crt \
  etcd-healthcheck-client.crt

scp ~/k8s-the-hardway/pki/etcd-healthcheck-client.crt \
  alice@100.76.110.9:/tmp/
```

On `masterK8s`:

``` bash
install -o root -g root -m 0644 \
  /tmp/etcd-healthcheck-client.crt \
  /etc/kubernetes/pki/etcd-healthcheck-client.crt
```

### 6.3 Install the etcd CA certificate

The public etcd CA certificate was copied from Arch to
`/tmp/etcd-ca.crt` on `masterK8s`, then installed:

``` bash
install -o root -g root -m 0644 \
  /tmp/etcd-ca.crt \
  /etc/kubernetes/pki/etcd-ca.crt
```

The CA private key was not copied.

### 6.4 Verify certificate/key matches

The etcd server certificate and key were checked using:

``` bash
openssl x509 \
  -in /etc/kubernetes/pki/etcd-server.crt \
  -pubkey -noout |
openssl pkey -pubin -outform DER |
sha256sum

openssl pkey \
  -in /etc/kubernetes/pki/etcd-server.key \
  -pubout -outform DER |
sha256sum
```

Observed matching hash:

``` text
726ff336cc783b6101e4aa353336b0daf60c9b4e3da88153aeb9322ac4e988f0
```

The health-check client certificate and key were checked using:

``` bash
openssl x509 \
  -in /etc/kubernetes/pki/etcd-healthcheck-client.crt \
  -pubkey -noout |
openssl pkey -pubin -outform DER |
sha256sum

openssl pkey \
  -in /etc/kubernetes/pki/etcd-healthcheck-client.key \
  -pubout -outform DER |
sha256sum
```

Observed matching hash:

``` text
5d666525e1c604d9c076fd6cdf14cce09b3a8153d0b424688706459da6bc991a
```

### 6.5 Verify certificate chains

The health-check client certificate was verified against the etcd CA on
`masterK8s`:

``` bash
openssl verify \
  -CAfile /etc/kubernetes/pki/etcd-ca.crt \
  /etc/kubernetes/pki/etcd-healthcheck-client.crt
```

Observed result:

``` text
/etc/kubernetes/pki/etcd-healthcheck-client.crt: OK
```

The API server's etcd client certificate was also verified against the
etcd CA:

``` bash
openssl verify \
  -CAfile /etc/kubernetes/pki/etcd-ca.crt \
  /etc/kubernetes/pki/apiserver-etcd-client.crt
```

Observed result:

``` text
/etc/kubernetes/pki/apiserver-etcd-client.crt: OK
```

## 7. Install TLS files under `/etc/etcd`

The etcd service runs as `etcd:etcd`. Its private keys are owned by
`root:etcd` with group-read permission, allowing the service to read
them without making them readable by everyone.

### 7.1 Server certificate, key, and CA

``` bash
install -o root -g root -m 0644 \
  /etc/kubernetes/pki/etcd-server.crt \
  /etc/etcd/etcd-server.crt

install -o root -g etcd -m 0640 \
  /etc/kubernetes/pki/etcd-server.key \
  /etc/etcd/etcd-server.key

install -o root -g root -m 0644 \
  /etc/kubernetes/pki/etcd-ca.crt \
  /etc/etcd/etcd-ca.crt
```

### 7.2 Health-check client certificate and key

``` bash
install -o root -g etcd -m 0640 \
  /etc/kubernetes/pki/etcd-healthcheck-client.key \
  /etc/etcd/etcd-healthcheck-client.key

install -o root -g root -m 0644 \
  /etc/kubernetes/pki/etcd-healthcheck-client.crt \
  /etc/etcd/etcd-healthcheck-client.crt
```

### 7.3 Final TLS file inventory

``` bash
ls -l /etc/etcd/
```

Observed files and modes:

``` text
-rw-r--r-- 1 root root 1801 ... etcd-ca.crt
-rw-r--r-- 1 root root 1866 ... etcd-healthcheck-client.crt
-rw-r----- 1 root etcd 3272 ... etcd-healthcheck-client.key
-rw-r--r-- 1 root root 1911 ... etcd-server.crt
-rw-r----- 1 root etcd 3272 ... etcd-server.key
```

Permission meanings:

  ------------------------------------------------------------------------
                          Mode Symbolic form         Use here
  ---------------------------- --------------------- ---------------------
                        `0644` `rw-r--r--`           Public CA and
                                                     certificate files

                        `0640` `rw-r-----`           Private keys readable
                                                     by root and the etcd
                                                     group

                        `0700` `rwx------`           etcd data directory
  ------------------------------------------------------------------------

## 8. etcd configuration

Configuration file: `/etc/etcd/etcd.yaml`

``` yaml
name: masterK8s
data-dir: /var/lib/etcd

listen-client-urls: https://127.0.0.1:2379
advertise-client-urls: https://127.0.0.1:2379

listen-peer-urls: http://127.0.0.1:2380
initial-advertise-peer-urls: http://127.0.0.1:2380

initial-cluster: masterK8s=http://127.0.0.1:2380
initial-cluster-state: new
initial-cluster-token: k8s-etcd-cluster

client-transport-security:
  cert-file: /etc/etcd/etcd-server.crt
  key-file: /etc/etcd/etcd-server.key
  client-cert-auth: true
  trusted-ca-file: /etc/etcd/etcd-ca.crt
```

Set ownership and mode:

``` bash
chown root:root /etc/etcd/etcd.yaml
chmod 0644 /etc/etcd/etcd.yaml
```

Observed mode:

``` text
-rw-r--r-- 1 root root ... /etc/etcd/etcd.yaml
```

`0644 = rw-r--r--`: root can write; all users can read. The YAML
contains file paths and service settings, not private key contents.

### Configuration explanation

-   `name`: member name, here `masterK8s`.
-   `data-dir`: persistent etcd database directory.
-   `listen-client-urls`: client addresses on which etcd accepts
    connections.
-   `advertise-client-urls`: client URL advertised to clients and
    cluster members.
-   `listen-peer-urls`: peer communication listener.
-   `initial-advertise-peer-urls`: peer URL advertised for this member.
-   `initial-cluster`: initial member map; this cluster has one member.
-   `initial-cluster-state: new`: bootstrap a new cluster.
-   `initial-cluster-token`: identifier for this initial cluster.
-   `client-transport-security`: client-facing TLS and authentication
    configuration.
-   `cert-file` and `key-file`: server certificate and corresponding
    private key for client transport.
-   `client-cert-auth: true`: require clients to present a trusted
    client certificate.
-   `trusted-ca-file`: CA used to validate client certificates.

### Important configuration correction

The first attempt placed `cert-file`, `key-file`, `client-cert-auth`,
and `trusted-ca-file` at the YAML root. etcd failed with:

``` text
TLS key/cert (--cert-file, --key-file) must be provided
for client url https://127.0.0.1:2379 with HTTPS scheme
```

The settings were moved under the `client-transport-security:` YAML
section. After that correction, etcd started successfully.

The corrected nesting is significant: the client-facing transport TLS
configuration belongs under `client-transport-security`.

## 9. systemd service

Unit file: `/etc/systemd/system/etcd.service`

``` ini
[Unit]
Description=etcd key-value store
Documentation=https://etcd.io/docs/
After=network.target

[Service]
User=etcd
Group=etcd
Type=notify
ExecStart=/usr/local/bin/etcd --config-file=/etc/etcd/etcd.yaml
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### Unit explanation

-   `User=etcd`, `Group=etcd`: run the database process without root
    privileges.
-   `Type=notify`: etcd notifies systemd when it has initialized.
-   `ExecStart`: launch etcd using the YAML configuration.
-   `Restart=on-failure`: restart after an unsuccessful exit.
-   `RestartSec=5`: wait five seconds before a restart.
-   `WantedBy=multi-user.target`: allow startup during normal system
    boot.

### Load and start

``` bash
systemctl daemon-reload
systemctl start etcd
systemctl status etcd --no-pager -l
```

The first start failed because of the misplaced TLS settings described
in Section 8. After correcting the YAML, the service reported:

``` text
Active: active (running)
```

The logs included:

``` text
grpc service status changed ... status: SERVING
serving client traffic securely ... address: 127.0.0.1:2379
```

### Enable at boot

After the health check succeeded:

``` bash
systemctl enable etcd
systemctl is-enabled etcd
systemctl is-active etcd
```

Observed output:

``` text
enabled
active
```

The service is enabled for automatic startup and was active at the time
of verification.

## 10. Authenticated etcd health check

The health-check client certificate and key are supplied to `etcdctl`.
The CA certificate verifies the etcd server certificate.

Run on `masterK8s`:

``` bash
etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/etcd/etcd-ca.crt \
  --cert=/etc/etcd/etcd-healthcheck-client.crt \
  --key=/etc/etcd/etcd-healthcheck-client.key \
  endpoint health
```

Observed result:

``` text
https://127.0.0.1:2379 is healthy: successfully committed proposal: took = 33.20707ms
```

This confirms: 1. `etcdctl` reached the local HTTPS endpoint. 2. The
server certificate could be verified using `etcd-ca.crt`. 3. The
health-check client certificate was accepted. 4. etcd successfully
committed the health-check proposal.

The health-check certificate is a dedicated client identity. The API
server uses its own separate `apiserver-etcd-client` certificate and
private key.

## 11. API server's etcd client credentials

The API server's client certificate and key are stored under
`/etc/kubernetes/pki/`:

``` text
/etc/kubernetes/pki/apiserver-etcd-client.crt
/etc/kubernetes/pki/apiserver-etcd-client.key
```

Observed permissions:

``` text
-rw-r--r-- 1 root root ... apiserver-etcd-client.crt
-rw------- 1 root root ... apiserver-etcd-client.key
```

-   Certificate: `0644 = rw-r--r--`.
-   Private key: `0600 = rw-------`.

Verify the certificate against the etcd CA:

``` bash
openssl verify \
  -CAfile /etc/kubernetes/pki/etcd-ca.crt \
  /etc/kubernetes/pki/apiserver-etcd-client.crt
```

Observed result:

``` text
/etc/kubernetes/pki/apiserver-etcd-client.crt: OK
```

The API server will later be configured with these etcd connection
arguments:

``` text
--etcd-servers=https://127.0.0.1:2379
--etcd-cafile=/etc/kubernetes/pki/etcd-ca.crt
--etcd-certfile=/etc/kubernetes/pki/apiserver-etcd-client.crt
--etcd-keyfile=/etc/kubernetes/pki/apiserver-etcd-client.key
```

These are recorded for the upcoming API server configuration phase. The
API server has not yet been configured or started.

## 12. Troubleshooting record

### Symptom

`systemctl start etcd` failed. The service entered an automatic restart
loop.

### Diagnostic commands

``` bash
systemctl status etcd --no-pager -l
journalctl -u etcd -n 50 --no-pager
```

### Relevant log error

``` text
TLS key/cert (--cert-file, --key-file) must be provided
for client url https://127.0.0.1:2379 with HTTPS scheme
```

### Cause and resolution

The TLS fields were at the wrong YAML level. They were moved under:

``` yaml
client-transport-security:
```

Then the service was started again:

``` bash
systemctl start etcd
systemctl status etcd --no-pager -l
```

It became `active (running)`, and the authenticated
`etcdctl endpoint health` command passed.

### Placeholder path mistake during CA verification

An initial verification command used the illustrative path
`/path/to/etcd-ca.crt`, which failed because that file did not exist.
The correct command used the installed path:

``` bash
openssl verify \
  -CAfile /etc/kubernetes/pki/etcd-ca.crt \
  /etc/kubernetes/pki/etcd-healthcheck-client.crt
```

It returned `OK`.

## 13. Operational checks

Useful commands for future checks:

``` bash
# Service state
systemctl status etcd --no-pager -l

# Is it configured to start at boot?
systemctl is-enabled etcd

# Is it running now?
systemctl is-active etcd

# Recent service logs
journalctl -u etcd -n 50 --no-pager

# Listening sockets
ss -lntp | grep -E ':(2379|2380)\b'

# Authenticated health check
etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/etcd/etcd-ca.crt \
  --cert=/etc/etcd/etcd-healthcheck-client.crt \
  --key=/etc/etcd/etcd-healthcheck-client.key \
  endpoint health
```

Do not delete or recreate `/var/lib/etcd` as a troubleshooting shortcut.
It contains the etcd database state. Before any destructive recovery
action, stop the service, establish what data exists, and make an
appropriate backup/recovery plan.

## 14. Next phase

The next document should cover the Kubernetes API server, for example:

`05-kube-apiserver.md`

That phase will configure the API server to: - Serve HTTPS using
`apiserver.crt` and `apiserver.key`. - Trust the Kubernetes CA for
client authentication. - Connect to etcd using the verified etcd client
certificate and CA. - Authenticate to kubelets using
`apiserver-kubelet-client.crt` and its key. - Use the front-proxy CA and
client certificate for aggregation. - Use the ServiceAccount signing key
pair. - Apply the chosen service CIDR, cluster DNS domain,
authorization, and admission settings.

The API server should only be started after its complete configuration
and required supporting files have been reviewed.

## 15. Official references

-   etcd documentation: https://etcd.io/docs/
-   etcd transport security:
    https://etcd.io/docs/v3.7/op-guide/security/
-   etcd configuration:
    https://etcd.io/docs/v3.7/op-guide/configuration/
-   Kubernetes certificates:
    https://kubernetes.io/docs/setup/best-practices/certificates/

------------------------------------------------------------------------

**Status as of 3 December 2026:** Single-member etcd `3.7.4` is
installed, running, enabled at boot, and passed an authenticated TLS
health check on `127.0.0.1:2379`. The Kubernetes API server
configuration remains the next phase.

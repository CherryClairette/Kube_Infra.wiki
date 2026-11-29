# 1. Details of Nodes

* `kube-1`: Control Plane Node + Worker Node
* `kube-2` : Worker Node
* `kube-3` : Worker Node

# 2. Ansible Commands That Are Useful

* `ansible-playbook -i inventory.ini site.yml --syntax-check` :
This checks that the playbook and roles are valid.

(before execution make sure that you are placed in the same repo as the **ansible/site.yml** file on the terminal)👏🥳

* `ansible all -i inventory.ini -m ping` : Check connection to worker nodes from **`kube-1`**

(The worker nodes need to be running... 🌟👌)

* `ansible-playbook -i inventory.ini site.yml` : Run playbook

* `ansible-inventory -i inventory.ini --graph` :
This graphs how Ansible understands your inventory.

What we want to have :

<img width="388" height="290" alt="image" src="https://github.com/user-attachments/assets/ef20a2cd-3552-403f-817c-ebe528d79819" />

# Modules in Ansible

* ansible.builtin.assert module : 

# 3. Roles in Ansible

We separated different responsabilities into different roles.

* `common` role is the basic Linux preparation that every Kubernetes node needs before Kubernetes-specific software is installed.
* `containerd` role installs and configures **containerd**, the container runtime that actually runs containers.
* `kubernetes` role installs the Kubernetes tools such as **kubeadm**, **kubelet**, and **kubectl**.
* `control_plane` role runs only on **kube-1** and initializes the Kubernetes control plane, typically with **kubeadm init**
* `join_workers` role runs on **kube-2** and **kube-3** and makes them join the cluster created by **kube-1**.
* `argocd` role runs only on **kube-1** if ArgoCD hasn't been installed or configured yet. It installs ArgoCD and sets it up.


## The `common` role
* disables `swap`.

Swap lets Linux move memory from RAM to disk. Kubernetes expects predictable memory management, so with the usual `kubeadm` setup we disable it to avoid Kubernetes and Linux disagreeing about memory usage.

* configures the `overlay` kernel module.

`overlay` is a Linux kernel module used by container runtimes for layered container filesystems. Container images are built from layers, and this helps `containerd` manage them efficiently.

* configures the `br_netfilter` kernel module.

This lets Linux inspect network traffic that crosses network bridges. Kubernetes networking often uses bridges or virtual interfaces, so this allows firewall/networking rules to apply to pod traffic.

* loads those kernel modules.

Normally Linux may refuse to forward packets between interfaces. Kubernetes needs packets to travel between pods, nodes, and services, so the machine must be able to act like a router.

* enables `net.ipv4.ip_forward`. (Enable port forwarding)

This makes bridged IPv4 traffic visible to iptables, which Kubernetes networking components may use for routing and filtering.

* enables bridged IPv6 traffic to pass through iptables.

Same idea, but for IPv6 traffic.

* applies the new kernel/network settings. (`sysctl`configuration)

This tells Linux to reload and apply the settings you placed in `/etc/sysctl.d/k8s.conf`.

**Result : The `common` role was applied to all three instances: `kube-1`, `kube-2`, and `kube-3`.**


## The `containerd` Role

* Install `containerd`

Kubernetes needs a `container runtime` to actually run containers.

* Create `/etc/containerd/config.toml`

`containerd`’s configuration file will live there.

* Use `systemd` for cgroups

Kubernetes and containerd should use the same cgroup management method, and on the system that should be `systemd`.

* Start `containerd`

containerd will start automatically when the machine boots and restart it now so the new configuration is used.

**Result : The `containerd` role was applied to all three instances; `kube-1`, `kube-2`, and `kube-3`.**



## The `Kubernetes` Role

* Added the official Kubernetes package repository to all three nodes.
* Installed `kubeadm`.

Lets you create a cluster with `kubeadm init` and join nodes with `kubeadm join`.

* Installed `kubelet`.

Runs on every node and makes sure the containers/pods assigned to that node are actually running.

* Installed `kubectl`.

Gives you the command-line tool to control and inspect Kubernetes.

* Enabled the kubelet service so it starts automatically when the machine boots.


## The `Control Plane` Role

## The `argocd` Role

* Installs ArgoCD
* Registers our private repo with ArgoCD using the provided ssh-key in argocd-vault.yml file 
* Applies the bootstrap manifest (only if it hasn't been configured yet).

> [!note]
> This role installs ArgoCD only if it hasn't been installed yet. It also configures it and runs the bootstrap manifest if it hasn't been ran once already.

# 4. Keycloak (Identity Provider)

Keycloak runs in the cluster as our **identity provider**. It will issue OIDC tokens so users can log in to the Kubernetes API through **dex**.

Unlike the roles above, Keycloak is **not installed by Ansible**. It is deployed through GitOps: **ArgoCD** watches the `keycloak/` directory and applies it with **Kustomize**.

## Folder layout

* `keycloak/base/` — all the real manifests (namespace, secrets, Postgres, Keycloak, routes).
* `keycloak/base/realm/kube-realm.json` — the realm imported at startup (groups, test user, dex client).
* `keycloak/overlays/dev/` and `keycloak/overlays/prod/` — environment overlays on top of `base/`.
* `keycloak/make-sealed-secrets.sh` — script that generates random passwords and seals them.

## The `namespace.yaml`

* Creates the `keycloak` namespace, labelled `app.kubernetes.io/part-of: platform`.

## The `sealed-secret.yaml`

A **SealedSecret** that only the Sealed Secrets controller in the cluster can decrypt. On the cluster it becomes the `keycloak-secrets` Secret and holds:

* `db-username` / `db-password` — the Postgres credentials.
* `admin-username` / `admin-password` — the Keycloak bootstrap admin.
* `dex-client-secret` — the shared secret between Keycloak and **dex**.
* `test-user-password` — the password for the `testuser` account defined in the realm.

> [!note]
> `sealed-secret.yaml` is generated by `make-sealed-secrets.sh`. The script also writes `../dex/base/sealed-keycloak-client.yaml` so that **Keycloak and dex share the same `dex-client-secret`**. 🔐

> [!warning]
> If the Sealed Secrets controller key is lost, none of these can be decrypted anymore — the key must be backed up (ansible-vault) before any cluster rebuild.

## The `postgres.yaml`

* Runs a single **PostgreSQL 17** StatefulSet called `keycloak-postgres` on port `5432`.
* Database name: `keycloak`. User/password come from `keycloak-secrets`.
* Uses a readiness/liveness probe based on `pg_isready`.
* ⚠️ **Storage is temporary (`emptyDir`)** because the cluster has no `StorageClass` yet. If the pod restarts, the database is wiped — but Keycloak will **re-import the realm** (groups, testuser, dex client) from `kube-realm.json` on its next start, so nothing is actually lost for now.
* **TODO**: switch to a `PersistentVolumeClaim` once EFS storage exists.

## The `keycloak.yaml`

* Runs **Keycloak `26.8.2`** as a Deployment, one replica.
* Started with `start --import-realm`, so `/opt/keycloak/data/import/*.json` is imported at boot (and skipped if the realm already exists).
* Environment variables:
  * `KC_HOSTNAME=https://keycloak.13.135.22.141.sslip.io` — the public URL (must be `https://` or dex will reject the issuer).
  * `KC_HTTP_ENABLED=true` + `KC_PROXY_HEADERS=xforwarded` — Keycloak sits behind Traefik, which does the TLS termination.
  * `KC_DB=postgres` + `KC_DB_URL=jdbc:postgresql://keycloak-postgres:5432/keycloak` — points to the Postgres Service above.
  * DB and admin credentials come from `keycloak-secrets`.
  * `DEX_CLIENT_SECRET` and `TEST_USER_PASSWORD` are also injected so the realm JSON can reference them as `${...}` placeholders.
* **Health endpoints** live on the management port `9000`:
  * `startupProbe` on `/health/started` (up to ~5 min for the first boot).
  * `readinessProbe` on `/health/ready`.
  * `livenessProbe` on `/health/live`.
* The realm JSON is mounted read-only from the `keycloak-realm` ConfigMap at `/opt/keycloak/data/import`.

## The `kube-realm.json`

This is the **realm imported at startup**, so the cluster always comes up with a known configuration. 🪄

* Realm name: `kube` (display name: "Kube project").
* **Groups**: `k8s-admins`, `k8s-viewers`.
* **User**: `testuser` (email `testuser@example.com`), member of `k8s-viewers`. Password comes from `${TEST_USER_PASSWORD}`.
* **Client**: `dex` — an OpenID Connect confidential client.
  * Secret: `${DEX_CLIENT_SECRET}` (the same one sealed into the dex namespace).
  * Redirect URI: `https://dex.13.135.22.141.sslip.io/callback`.
  * A **group-membership mapper** adds a `groups` claim to the ID/access/userinfo tokens — this is what lets Kubernetes RBAC map a logged-in user to `k8s-admins` or `k8s-viewers`.

## The `http-route.yaml` and `https-route.yaml` (Gateway API)

Traffic reaches Keycloak through the Traefik Gateway, using **Gateway API HTTPRoutes**:

* `keycloak-https` (`https-route.yaml`) — the real route. It attaches to the `dev-traefik-gateway` Gateway in the `traefik` namespace, section `websecure-keycloak`, on hostname `keycloak.13.135.22.141.sslip.io`, and forwards traffic to the `keycloak` Service on port `8080`.
* `keycloak-http-redirect` (`http-route.yaml`) — attaches to the same Gateway on section `web-keycloak` and **301-redirects** every plain-HTTP request to `https://`.

Both routes are annotated with `argocd.argoproj.io/sync-wave: "40"` so ArgoCD applies them **after** the Gateway, cert-manager and Keycloak itself are already in place.

## The `kustomization.yaml` (base)

Ties everything together:

* Sets `namespace: keycloak` and adds the `app.kubernetes.io/part-of: platform` label on every resource.
* Lists the resources in order: `namespace → sealed-secret → postgres → keycloak → https-route → http-route`.
* A `configMapGenerator` turns `realm/kube-realm.json` into the `keycloak-realm` ConfigMap that gets mounted into the Keycloak pod.

The `overlays/dev/` and `overlays/prod/` kustomizations just reference `../../base` for now — real environment-specific tweaks will live there later.

## The `make-sealed-secrets.sh` script

Used **once**, to bootstrap the secrets before the first commit:

* Generates four random 32-character passwords (`db-password`, `admin-password`, `dex-client-secret`, `test-user-password`) with `openssl rand`.
* Builds a plain `keycloak-secrets` Secret with `kubectl create secret --dry-run=client`, pipes it through `kubeseal`, and writes the result to `base/sealed-secret.yaml`.
* Does the same for `dex-keycloak-client` in `../dex/base/sealed-keycloak-client.yaml`, sealing the **same** `dex-client-secret` — so Keycloak and dex agree.
* Refuses to run if `base/sealed-secret.yaml` already exists (to avoid silently rotating passwords).
* Can be run offline with `--cert pub-cert.pem` (fetch the cert first with `kubeseal --fetch-cert > pub-cert.pem`). 💻

> [!note]
> **No plaintext is ever written to disk.** Both files it produces are safe to commit. To read the passwords back, decode them from the live Secret in the cluster.

**Result : Keycloak is deployed by ArgoCD on `kube-1` (via the control plane), reachable at `https://keycloak.13.135.22.141.sslip.io`, with the `kube` realm pre-loaded and ready for dex to talk to it.**
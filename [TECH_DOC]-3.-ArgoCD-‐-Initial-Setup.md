# Purpose

Argo CD continuously reconciles Kubernetes resources from Git. Ansible
performs the initial installation and bootstrap. Later changes are made by
committing manifests to Git, which acts as a single source of truth.

```text
Ansible
  └── installs Argo CD
      └── registers the private repository
          └── applies root-app.yaml
              └── Argo CD manages child Applications from Git
```

See [VI. Cheat sheet](https://github.com/CherryClairette/Kube_Infra/wiki/VI.-Cheat-sheet) for more details on what ArgoCD is.

> [!NOTE]
> How the nodes, the cluster and Argo CD itself are provisioned is documented separately: [Cluster provisioning with Ansible](https://github.com/CherryClairette/Kube_Infra/wiki/%5BTECH_DOC%5D-2.-Kubernetes-Cluster-Setup-on-AWS).

# Repository structure

```text
argocd/
├── bootstrap/
│   └── root-app.yaml
├── apps/
│   ├── test/              # temporary bootstrap/synchronization test
│   ├── networking.yaml
│   ├── identity.yaml
│   ├── observability.yaml
│   ├── logging.yaml
│   ├── dashboard.yaml
│   ├── security.yaml
│   ├── registry.yaml
│   └── storage.yaml
└── components/
    └── <component>/
        ├── base/
        └── overlays/
            ├── dev/
            └── prod/
```

`apps/` contains Argo CD `Application` resources. Each application points to
the Kustomize overlay for one component.

`components/` contains the Kubernetes resources managed by those applications.
The `base/` directory contains shared resources. Environment-specific changes
belong in `overlays/dev/` or `overlays/prod/`.

The `apps/test/` directory exists only to validate the Argo CD bootstrap and
Git synchronization flow. It is not a permanent infrastructure component.

# Bootstrap

The Ansible role:

1. Installs Argo CD if it is not already installed.
2. Waits for Argo CD CRDs and workloads.
3. Creates the private repository Secret (ssh key from ansible vault).
4. Applies `argocd/bootstrap/root-app.yaml` once.

The root application is the entry point. It points to the selected directory
under `argocd/apps/`. Argo CD then creates and manages the child applications.

Re-running Ansible is not required for normal Git changes. Argo CD detects
commits and synchronizes them automatically.

## Private repository access

Create a dedicated read-only SSH key (in our case on the control-plane but it can be created wherever, adapt paths if necessary):

```bash
ssh-keygen -t ed25519 \
  -f /home/ec2-user/.ssh/argocd_github \
  -C "argocd-readonly@kube-infra"
chmod 600 /home/ec2-user/.ssh/argocd_github
cat /home/ec2-user/.ssh/argocd_github.pub
```

Add the public key to GitHub. Never commit or upload the private key.

Store the private key in an encrypted Ansible Vault file:

```yaml
argocd_repository_ssh_private_key: |
  -----BEGIN OPENSSH PRIVATE KEY-----
  ...
  -----END OPENSSH PRIVATE KEY-----
```

Run the role:

```bash
ansible-playbook \
  -i ansible/inventory.ini \
  ansible/site.yml \
  --tags argocd \
  --ask-vault-pass \
  -e @ansible/argocd-vault.yml
```

> [!WARNING]
> `no_log: true` hides secret values from Ansible output but is not an access
> control. Protect the Vault password and the machine running Ansible.

# Kustomize environments

Kustomize combines a shared base with an environment overlay:

```text
overlay
  └── base
      └── Kubernetes resources
```

Use `dev` and `prod` overlays only when they represent real deployment
targets. An overlay can change names, labels, images, replicas, URLs, and
resource settings without duplicating the base manifests.

# Key rotation

1. Generate a replacement SSH key using the same steps from [Private repository access](#private-repository-access).
2. Add its public key to GitHub.
3. Replace `argocd_repository_ssh_private_key` in Ansible Vault.
4. Re-run the Argo CD role.
5. Verify the applications can synchronize.
6. Remove the old public key from GitHub and delete the old private key.

If a key is exposed, revoke it on GitHub immediately.

# Test and verify the setup

Argo CD runs on the control plane in the `argocd` namespace.

For the first setup, run the role:

```bash
ansible-playbook -i ansible/inventory.ini ansible/site.yml \
  --tags argocd --ask-vault-pass -e @ansible/argocd-vault.yml
```

If Argo CD is already installed, you can also apply the root application on the control
plane instead:

```bash
kubectl --kubeconfig=/etc/kubernetes/admin.conf \
  apply -f argocd/bootstrap/root-app.yaml
```

Check the applications:

```bash
kubectl --kubeconfig=/etc/kubernetes/admin.conf \
  -n argocd get applications
```

## Test application

> [!note]
> The `apps/test/` application is temporary and exists only for the initial
Argo CD synchronization test. 

While the test application exists, change `status` in
`argocd/components/test/base/configmap.yaml`, commit and push the change to the
branch in `targetRevision`. Wait a few minutes for Argo CD to synchronize, then
run:

```bash
kubectl --kubeconfig=/etc/kubernetes/admin.conf \
  -n argocd-test-dev get configmap dev-argocd-test \
  -o jsonpath='{.data.status}{"\n"}'
```

The output should contain the new value. This confirms that Argo CD detected a
Git change and updated Kubernetes without re-running Ansible.

---

> [!NOTE]
> **Continue with** [ArgoCD - Applications setup](https://github.com/CherryClairette/Kube_Infra/wiki/%5BTECH_DOC%5D-4.-ArgoCD-%E2%80%90-Applications-setup), which covers the applications that Argo CD deploys from Git after this setup.
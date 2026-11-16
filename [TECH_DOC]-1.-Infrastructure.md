[app-setup]: https://github.com/CherryClairette/Kube_Infra/wiki/b.-ArgoCD-%E2%80%90-Applications-setup
[initial]: https://github.com/CherryClairette/Kube_Infra/wiki/ArgoCD-%E2%80%90-Initial-Setup
[provisioning]: https://github.com/CherryClairette/Kube_Infra/wiki/Kubernetes-Cluster-Setup-on-AWS
[kube-infra]: https://github.com/CherryClairette/Kube_infra
[kube-app]: https://github.com/CherryClairette/Kube_app

# Cluster

## Infrastructure diagram

<img width="500" height="500" alt="Cluster architecture: instances, nodes and pods" src="https://github.com/user-attachments/assets/8c60a0aa-05e2-46db-a557-da203a449b97" />

<details>
<summary>Mermaid source of the diagram (editable)</summary>

```mermaid
flowchart TB
    user(["Internet<br/>13.135.22.141"])

    subgraph cluster["Kubernetes cluster (3 nodes)"]
        subgraph vm1["EC2 instance kube-1 (10.0.0.179, stable public IP)"]
            ha["haproxy<br/>:80 → 30080<br/>:443 → 30443<br/>(host service, Ansible)"]
            subgraph node1["Node kube-1: control plane + worker"]
                direction TB
                ag1["kubelet + containerd<br/>(Ansible)"]
                cp["Control plane pods<br/>apiserver · etcd · scheduler<br/>controller-manager<br/>(Ansible, kubeadm)"]
                sys1["cilium · kube-proxy<br/>(Ansible)"]
                argo["Argo CD pods<br/>(installed by Ansible)"]
                app1["Traefik pod<br/>(Argo CD)"]
            end
        end

        subgraph vm2["EC2 instance kube-2 (10.0.0.35)"]
            subgraph node2["Node kube-2: worker"]
                direction TB
                ag2["kubelet + containerd<br/>(Ansible)"]
                sys2["cilium · kube-proxy<br/>(Ansible)"]
                app2["cert-manager · applications<br/>(Argo CD)"]
            end
        end

        subgraph vm3["EC2 instance kube-3 (10.0.0.178)"]
            subgraph node3["Node kube-3: worker"]
                direction TB
                ag3["kubelet + containerd<br/>(Ansible)"]
                sys3["cilium · kube-proxy<br/>(Ansible)"]
                app3["applications<br/>(Argo CD)"]
            end
        end
    end

    subgraph legend["Who manages what"]
        direction LR
        l1["Provisioned by Ansible<br/>(once, before Argo CD)"]
        l2["Deployed by Argo CD<br/>(from Git, continuously)"]
    end

    user -- "HTTP / HTTPS" --> ha
    ha -- "NodePort 30080 / 30443" --> app1
    node1 <-- "Cilium overlay (VXLAN)" --> node2
    node2 <-- "Cilium overlay (VXLAN)" --> node3

    classDef ansible fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    classDef argocd fill:#dcfce7,stroke:#16a34a,color:#14532d;
    class ag1,ag2,ag3,cp,sys1,sys2,sys3,argo,ha,l1 ansible;
    class app1,app2,app3,l2 argocd;
    style user fill:#f3f4f6,stroke:#6b7280,color:#111827
    style cluster fill:#ffffff,stroke:#9ca3af
    style legend fill:#ffffff,stroke:#9ca3af,stroke-dasharray: 4 4
```

</details>

Read the diagram from the outside in:

- A **cluster** is a group of machines that work together as one Kubernetes platform. Here it has three: one control plane (`kube-1`) that manages the cluster, and workers that run the applications.
- An **instance** is an EC2 virtual machine (the "machine"). Each runs Amazon Linux 2023 on ARM (`aarch64`).
- A **node** is the role an instance plays in the cluster, not a separate machine. Once `kubelet` and `containerd` run on an instance and it has joined the cluster, Kubernetes sees it as a node. Here, one instance is exactly one node.
- A **pod** is one or more containers running on a node.

> [!NOTE]
> The workload placement in the diagram ("Argo CD, Traefik on kube-1", "cert-manager on kube-2") is **illustrative**. Kubernetes schedules pods wherever there is room. Check the real placement with `kubectl get pods -A -o wide`.

The **colours show who manages each part**, which is why the node agents and the platform pods are not in the same colour even though they sit in the same node:

| Colour | Managed by | What it covers | Changed by |
|---|---|---|---|
| Blue | Provisioning with Ansible, once, **before** Argo CD exists | `kubelet` and `containerd` (they are what makes an instance a node), the control plane pods, Cilium, `kube-proxy`, the installation of Argo CD itself, and `haproxy` on `kube-1` | Re-running the provisioning |
| Green | **Argo CD**, continuously, from Git | Traefik, cert-manager, Sealed Secrets, the applications | A commit in Git |

Argo CD can only manage what exists **as Kubernetes objects**. `kubelet`, `containerd` and `haproxy` are services on the machine, and the control plane and Cilium must exist before Argo CD can start. That is why they belong to the provisioning, not to Git. See [Cluster provisioning](provisioning).

> [!NOTE]
> **Why some parts are provisioned with Ansible and not deployed by Argo CD.** The rule is: what is **"needed before Argo CD can run"**? 
> 
> Argo CD is itself a workload: to start and pull from Git it needs a working node, a control plane and a pod network. What it depends on cannot be deployed by it, so those parts are provisioned first, together with the installation of Argo CD itself:
> - `kubelet`, `containerd` and `haproxy` are services on the machine, **not** Kubernetes objects, so Argo CD cannot manage them at all.
> - The control plane components are static pods that `kubelet` starts from files on the node, which lets the cluster exist before any Git is involved.
> - Cilium and `kube-proxy` are real Kubernetes workloads, but without a pod network Argo CD cannot start or reach Git.
>
> Everything that depends on Argo CD (Traefik, cert-manager, Sealed Secrets, the applications) is deployed by Argo CD from Git. 

## Machines

| Name | Role | Private IP | Public IP | Notes |
|---|---|---|---|---|
| `kube-1` | Control plane **and** worker | `10.0.0.179` | **Stable** (`13.135.22.141`) | Entry point of the whole platform, runs `haproxy` |
| `kube-2` | Worker | `10.0.0.35` | Changes at each restart | Not reachable from the outside |
| `kube-3` | Worker | `10.0.0.178` | Changes at each restart | Same |

Only ports **80 and 443** are open inbound from the Internet.

## What is outside Git

| Layer | Described in | Managed by |
|---|---|---|
| Nodes, container runtime, kubeadm, Cilium, **installation** of Argo CD and the first `root-app` | [Cluster provisioning](provisioning) | Provisioning, run once |
| Everything deployed **once Argo CD is running** | [ArgoCD - Applications setup](argo-setup) | **Argo CD**, automatically from Git |
| Host services outside Kubernetes (`haproxy` on `kube-1`) | [Cluster provisioning](provisioning) | Provisioning, run once |

> [!NOTE]
> `haproxy` runs on `kube-1` as a host service, configured by the provisioning. It forwards `:80 → 30080` and `:443 → 30443` in TCP mode. These NodePorts must always match the Traefik values (see [Section 4 of ArgoCD - Applications setup](argo-setup#4-how-traffic-reaches-the-cluster)).

## Versions

| Component | Version | Managed by |
|---|---|---|
| Cilium | chart `1.20.4` (VXLAN tunnel, kube-proxy kept) | Provisioning (not managed by Argo CD) |
| Argo CD | `v3.5.6` | Bootstrap (README), configuration through Git (step 6) |
| Gateway API CRDs | `v1.7.0` (standard channel) | Argo CD |
| Traefik | chart `42.3.2` | Argo CD |
| cert-manager | chart and CRDs `v1.21.3` | Argo CD |
| Sealed Secrets | controller `v0.27.3` | Argo CD |

---

# Repository infrastructure

The project is split across repositories that each have one scope. Everything the cluster runs is described in Git, and the cluster is reconciled from those repositories.

```mermaid
flowchart LR
    dev["Developers"] -- "pull request" --> infra["infra-repo<br/>platform and provisioning"]
    dev -- "pull request" --> app["app-repo<br/>the application"]
    infra -- "watched by" --> argo["Argo CD<br/>(in the cluster)"]
    app -- "watched by" --> argo
    argo -- "applies" --> cluster["Kubernetes cluster"]
```

## Repositories and branches

The brief requires two repositories, one per scope:

| Repository | Content | 
|---|---|
| **infra-repo** ([Kube_Infra](kube-infra)) | Cluster provisioning, platform manifests, documentation | 
| **app-repo** ([Kube_app](kube-app)) | Helm chart and GitOps config of the application |

Branches: `main` and `dev` are protected, work happens on feature branches (for example `feat/argo-cd`). 

## Why separate repositories

Each scope has its own lifecycle, its own reviewers and its own release rhythm, so they live apart:

| | infra-repo | app-repo |
|---|---|---|
| **Concern** | The platform the application runs on | The application itself |
| **Changes** | Rarely, and with a wide impact on the cluster | Often, with each new version |
| **Typical content** | Provisioning code, platform components, GitOps manifests, documentation | Source or chart of the application, its configuration per environment |
| **Reviewed by** | Whoever operates the platform | Whoever develops the application |

A change to one repository must never be required to ship a change to the other, except when the application needs a new platform feature (a new hostname, a new certificate, a new policy).

## Access and secrets

- Each repository is private. The cluster reads it with a **dedicated read-only deploy key**, never with a personal token.
- **No secret is ever committed in plain text.** Secrets are encrypted before they reach Git, and private keys, tokens and vault passwords stay out of the repositories.
- Commits are made from each contributor's own account, so every change can be traced to a person.
- Deleting a leaked secret from Git is not enough: they are **revoked and replaced** immediately.
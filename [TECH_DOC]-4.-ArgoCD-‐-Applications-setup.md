[initial]: https://github.com/CherryClairette/Kube_Infra/wiki/ArgoCD-%E2%80%90-Initial-Setup

[provisioning]: https://github.com/CherryClairette/Kube_Infra/wiki/Kubernetes-Cluster-Setup-on-AWS

# Introduction

This page continues the [ArgoCD - Initial Setup](initial). The README explains how Argo CD is bootstrapped: purpose, repository structure, the `root-app`, private repository access, Kustomize environments, key rotation and the first verification. This page starts where it stops and documents **what Argo CD deploys once it is running**, and how.

# Table of contents

1. [What this document covers](#what-this-document-covers)
2. [Repository layout and applications](#repository-layout-and-applications)
2. [How traffic reaches the cluster](#how-traffic-reaches-the-cluster)
3. [Platform Setup](#platform-setup)
4. [From the test app to the real application (Helm)](#from-the-test-app-to-the-real-application-helm)
5. [Operations cheat sheet](#operations-cheat-sheet)
6. [Troubleshooting](#troubleshooting)
7. [Known limitations and technical debt](#known-limitations-and-technical-debt)
8. [Screenshot checklist](#screenshot-checklist)

---

# What this document covers

Once the `root-app` is applied (see [ArgoCD - Initial Setup](https://github.com/CherryClairette/Kube_Infra/wiki/ArgoCD-%E2%80%90-Initial-Setup)), **Argo CD deploys everything else from Git**. This page documents the resulting platform, and how it has been configured step by step.

| Step | What | Argo CD application(s) | Defined in | 
|---|---|---|---|
| 1 | Gateway API CRDs | `gateway-api` | `argocd/components/gateway-api` | 
| 2 | Traefik ingress controller | `traefik` | `argocd/components/networking/overlays/dev/values.yaml` | 
| 3 | HTTP test route with a test app (`whoami`) - _TEMPORARY_ | `argocd-test-dev` | `argocd/components/test` | 
| 4 | cert-manager and a Let's Encrypt **staging** issuer | `cert-manager-crds`, `cert-manager`, `cert-manager-config` | `argocd/components/cert-manager*` | 
| 5 | HTTPS: certificates, `ReferenceGrant`, HTTP to HTTPS redirect | `cert-manager-config`, `argocd-test-dev` | `argocd/components/cert-manager`, `.../test` | 
| 6 | Argo CD web UI through a `HTTPRoute` | `argocd-ui` | `argocd/components/argocd-ui` | 
| 7 | Sealed Secrets controller | `sealed-secrets` | `argocd/components/sealed-secrets` | 


---

# Repository layout and applications

The README describes the base structure (`bootstrap/`, `apps/`, `components/`, `overlays/`) for ArgoCD. 

## Repository layout for ArgoCD

Below, a representation of the ArgoCD part of the repository.

```

argocd/
│── bootstrap/root-app.yaml      # the only object applied by hand (once)
│── apps/                        # one Argo CD Application per component
│   ├── gateway-api.yaml  
│   ├── traefik.yaml  
│   ├── cert-manager*.yaml
│   ├── argocd-ui.yaml  
│   ├── sealed-secrets.yaml
│   ├── networking.yaml  
│   ├── identity.yaml  
│   ├── observability.yaml  
│   ├── logging.yaml
│   ├── dashboard.yaml  
│   ├── security.yaml  
│   ├── registry.yaml  
│   ├── storage.yaml   
│   └── test/dev-test.yaml       # temporary test application
└── components/                  # what each application deploys
    └── <component>/{base,overlays/{dev,prod}}/
```

## Application tree (app-of-apps)

```mermaid
flowchart TB
    dev["git push<br/>(feature branch)"] --> git[("GitHub: Kube_Infra<br/>branch feat/argo-cd (main in prod)")]
    boot["Bootstrap<br/>(once, see README)"] -- "kubectl apply" --> root
    git -- "pulled over SSH<br/>(deploy key)" --> rs["argocd-repo-server"]
    rs --> root

    subgraph argocd["Namespace argocd"]
        root["root-app<br/>path argocd/apps (recurse)"]
        root --> c1["gateway-api"]
        root --> c2["cert-manager-crds"]
        root --> c3["traefik"]
        root --> c4["cert-manager"]
        root --> c5["sealed-secrets"]
        root --> c6["cert-manager-config"]
        root --> c7["argocd-ui"]
        root --> c8["argocd-test-dev"]
        root --> c9["etc."]
    end
```

1. `root-app` watches `argocd/apps/` (with `recurse: true`, so `apps/test/` is included). Every YAML file there is an Argo CD `Application`.
2. Each child `Application` points at a path (Kustomize) or a chart (Helm) and deploys it into the cluster.
3. A change merged in Git is detected, compared with the live state, and applied: **Git is the source of truth**.

> [!NOTE]
> `root-app` itself is **not** watched by Argo CD. Editing `root-app.yaml` in Git does nothing until you `kubectl apply` it again. Changes to the children, however, flow through `root-app` automatically.

## Application inventory

| Application | Wave | Source | Destination namespace |
|---|---|---|---|
| `gateway-api` | -10 | Kustomize, remote `standard-install.yaml` v1.7.0 | `argocd` (CRDs are cluster-wide) |
| `cert-manager-crds` | 0 | Kustomize, remote `cert-manager.crds.yaml` v1.21.3 | `cert-manager` |
| `traefik` | 10 | Helm chart `traefik` 42.3.2 + values from Git | `traefik` |
| `cert-manager` | 10 | Helm chart `cert-manager` v1.21.3, inline values | `cert-manager` |
| `sealed-secrets` | 10 | Kustomize, remote `controller.yaml` v0.27.3 | `kube-system` |
| `cert-manager-config` | 20 | Kustomize (issuer, certificates, grant) | `cert-manager` (+ `traefik-tls`) |
| `argocd-test-dev` | none | Kustomize, test app | `argocd-test-dev` |
| `argocd-ui` | 50 | Kustomize (config, routes) | `argocd` |
| `networking`, `identity`, `observability`, `logging`, `dashboard`, `security`, `registry`, `storage` | none | Placeholder `ConfigMap` | one namespace each |

## Sync waves: the order things are created

Waves apply **in ascending order**, and Argo CD waits for the objects of one wave to be healthy before starting the next. The order matters because each layer needs the previous one:

```
-10  gateway-api:                                 the Gateway API CRDs must exist first
  0  cert-manager-crds:                           cert-manager's CRDs
 10  traefik, cert-manager and sealed-secrets:    the controllers*
 20  cert-manager-config:                         the issuer* needs cert-manager 
                                                  (and its webhook*) running
 50  argocd-ui:                                   the UI route needs Traefik, 
                                                  the Gateway and the certificate
```

Waves are used at two levels: between applications (the annotation on the `Application`) and inside an application (annotation on each manifest, for example the issuer at wave 20, the certificates and the `Gateway` at 30, the `HTTPRoute`s at 40).

> [!NOTE]
> **Controllers, webhooks and issuers** *
>
> - **Controller:** a program running in the cluster that continuously compares what you *asked for* (a Kubernetes object such as a `Certificate`) with what *exists*, and acts to make them match. cert-manager's controller sees a `Certificate`, requests it from Let's Encrypt, and stores the result in a `Secret`. Traefik and Argo CD work the same way.
> - **Webhook:** a small service that Kubernetes calls **before** it saves an object, to check it (validating webhook) or to adjust it (mutating webhook). cert-manager's webhook rejects an invalid `Certificate` or `ClusterIssuer` immediately, and fills in default values. If it is not running, creating those objects fails with `failed calling webhook`.
> - **Issuer** (`Issuer` or `ClusterIssuer`): an object that tells cert-manager **where certificates come from** and how to prove domain ownership. Ours points to Let's Encrypt (staging first) and uses the HTTP-01 challenge. An `Issuer` works in one namespace, a `ClusterIssuer` in the whole cluster.
>
> In short: the **issuer** describes the source, the **controller** does the work, and the **webhook** checks the objects on the way in.

## Patterns and options used

| Pattern or option | What it does and why |
|---|---|
| **Kustomize `base/` + `overlays/{dev,prod}/`** | Define a component once, vary only what differs per environment (URLs, replicas, resources) |
| **Multi-source Helm application** (`ref: values`) | The chart comes from the vendor's Helm repo, the **values file comes from our Git repo**, so config is reviewed like code |
| `prune: true` | Objects removed from Git are removed from the cluster |
| `selfHeal: true` | Manual changes in the cluster are reverted to match Git |
| `CreateNamespace=true` | Argo CD creates the destination namespace |
| `ServerSideApply=true` | The API server merges the manifest. Needed for very large CRDs, and avoids ownership conflicts |
| `ServerSideDiff=true` | Argo CD compares against a **dry-run** of the API server instead of raw text, so schema defaults added to CRDs do not show as drift |
| `IncludeMutationWebhook=true` | Also includes cert-manager's mutating webhook in that dry-run |
| `ApplyOutOfSyncOnly=true` | Re-applies only the objects that differ (faster partial syncs) |

> [!TIP]
> Without `ServerSideDiff`, applications that contain CRDs (Gateway API, cert-manager issuers) stay `OutOfSync` forever even though nothing is wrong. The logs then repeat "partial sync operation ... successful". See [troubleshooting](#8-troubleshooting).

## Daily workflow

1. Create a branch, change a manifest or a values file.
2. Open a pull request (`main` and `dev` are protected).
3. After the merge, Argo CD detects the commit (polling every few minutes) and syncs.
4. Check the result: `kubectl -n argocd get applications` (want `Synced` and `Healthy`).

<img width="200" height="150" alt="Argo CD application list: all Synced and Healthy" src="https://github.com/user-attachments/assets/7109d3af-da97-4522-9fde-5b817b4749e4" />

Other read-only checks without a login or a port-forward, directly on `kube-1` include:

```bash
kubectl config set-context --current --namespace=argocd
argocd app list --core
argocd app diff <app> --core        # empty output means no difference
```

---

# How traffic reaches the cluster

```mermaid
sequenceDiagram
    participant U as Browser
    participant H as haproxy on kube-1 (:80, :443)
    participant N as NodePort 30080 and 30443
    participant T as Traefik pod
    participant S as Service and pods

    U->>H: https://app.13.135.22.141.sslip.io
    H->>N: TCP passthrough to 10.0.0.179:30443
    N->>T: kube-proxy forwards to the Traefik pod, on any node
    T->>T: terminate TLS, match the HTTPRoute
    T->>S: plain HTTP to the backend Service
```

| Hop | Detail |
|---|---|
| **sslip.io** | Public DNS service: any name containing an IP resolves to that IP. `app.13.135.22.141.sslip.io` resolves to `13.135.22.141`. No DNS record to manage |
| **haproxy** | Listens on 80 and 443 of `kube-1`, forwards raw TCP (`mode tcp`, so TLS is **not** terminated here) to the Traefik NodePorts |
| **NodePort** | A Kubernetes `Service` of type `NodePort` opens the same port on **every** node. kube-proxy routes it to the Traefik pod wherever it runs |
| **Traefik** | Terminates TLS and routes by hostname and path according to the Gateway API objects |

> [!IMPORTANT]
> The NodePort numbers must be identical in **two** places: `ports.web.nodePort: 30080` and `ports.websecure.nodePort: 30443` in the Traefik values, and the `server` lines of `haproxy.cfg`. If they differ, the site is down with no error in Kubernetes.

When curling the control-plane's public IP, we should reach Traefik's default 404 page:

<img width="250" height="100" alt="curl -ik https://13.135.22.141 returning Traefik's 404 page" src="https://github.com/user-attachments/assets/1e5f67f8-1c08-4efd-a1f1-34527fd8441f" />

---

# Platform Setup
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Introduction</h1>
<p>This page continues the <a href="https://claude.ai/chat/initial">ArgoCD - Initial Setup</a>. That page explains how Argo CD is bootstrapped: purpose, repository structure, the <code>root-app</code>, private repository access, Kustomize environments, key rotation and the first verification. This page starts where it stops and documents <strong>what Argo CD deploys once it is running</strong>, and how.</p>
<h1>Table of contents</h1>
<ol>
<li><a href="https://claude.ai/chat/2f014fc4-91d9-47d0-8d8a-b8d1ed9282cf#what-this-document-covers">What this document covers</a></li>
<li><a href="https://claude.ai/chat/2f014fc4-91d9-47d0-8d8a-b8d1ed9282cf#repository-layout-and-applications">Repository layout and applications</a></li>
<li><a href="https://claude.ai/chat/2f014fc4-91d9-47d0-8d8a-b8d1ed9282cf#how-traffic-reaches-the-cluster">How traffic reaches the cluster</a></li>
<li><a href="https://claude.ai/chat/2f014fc4-91d9-47d0-8d8a-b8d1ed9282cf#platform-setup">Platform Setup</a></li>
<li><a href="https://claude.ai/chat/2f014fc4-91d9-47d0-8d8a-b8d1ed9282cf#from-the-test-app-to-the-real-application-helm">From the test app to the real application (Helm)</a></li>
<li><a href="https://claude.ai/chat/2f014fc4-91d9-47d0-8d8a-b8d1ed9282cf#troubleshooting">Troubleshooting</a></li>
<li><a href="https://claude.ai/chat/2f014fc4-91d9-47d0-8d8a-b8d1ed9282cf#future-improvements">Future improvements</a></li>
</ol>
<hr>
<h1>What this document covers</h1>
<p>Once the <code>root-app</code> is applied (see <a href="https://github.com/CherryClairette/Kube_Infra/wiki/ArgoCD-%E2%80%90-Initial-Setup">ArgoCD - Initial Setup</a>), <strong>Argo CD deploys everything else from Git</strong>. This page documents the resulting platform, and how it has been configured step by step.</p>

Step | What | Argo CD application(s) | Defined in
-- | -- | -- | --
1 | Gateway API CRDs | gateway-api | argocd/components/gateway-api
2 | Traefik ingress controller | traefik | argocd/components/networking/traefik/values-dev.yaml
3 | HTTP test route with a test app (whoami) - TEMPORARY | argocd-test-dev and traefik-gateway (the shared Gateway) | argocd/components/test, argocd/components/networking/gateway
4 | cert-manager and a Let's Encrypt staging issuer | cert-manager-crds, cert-manager, cert-manager-config | argocd/components/cert-manager*
5 | HTTPS: certificates, ReferenceGrant, HTTP to HTTPS redirect | cert-manager-config, argocd-test-dev | argocd/components/cert-manager, .../test
6 | Argo CD web UI through a HTTPRoute | argocd-ui | argocd/components/argocd-ui
7 | Sealed Secrets controller | sealed-secrets | argocd/components/sealed-secrets
8 | Harbor private container registry | harbor-config, harbor (plus the Gateway listeners and the certificate it needs) | argocd/components/registry

</body></html><!--EndFragment-->
</body>
</html>[initial]: https://github.com/CherryClairette/Kube_Infra/wiki/ArgoCD-%E2%80%90-Initial-Setup

[provisioning]: https://github.com/CherryClairette/Kube_Infra/wiki/Kubernetes-Cluster-Setup-on-AWS

# Introduction

This page continues the [[ArgoCD - Initial Setup](https://claude.ai/chat/initial)](initial). That page explains how Argo CD is bootstrapped: purpose, repository structure, the `root-app`, private repository access, Kustomize environments, key rotation and the first verification. This page starts where it stops and documents **what Argo CD deploys once it is running**, and how.

# Table of contents

1. [[What this document covers](https://claude.ai/chat/2f014fc4-91d9-47d0-8d8a-b8d1ed9282cf#what-this-document-covers)](#what-this-document-covers)
2. [[Repository layout and applications](https://claude.ai/chat/2f014fc4-91d9-47d0-8d8a-b8d1ed9282cf#repository-layout-and-applications)](#repository-layout-and-applications)
3. [[How traffic reaches the cluster](https://claude.ai/chat/2f014fc4-91d9-47d0-8d8a-b8d1ed9282cf#how-traffic-reaches-the-cluster)](#how-traffic-reaches-the-cluster)
4. [[Platform Setup](https://claude.ai/chat/2f014fc4-91d9-47d0-8d8a-b8d1ed9282cf#platform-setup)](#platform-setup)
5. [[From the test app to the real application (Helm)](https://claude.ai/chat/2f014fc4-91d9-47d0-8d8a-b8d1ed9282cf#from-the-test-app-to-the-real-application-helm)](#from-the-test-app-to-the-real-application-helm)
6. [[Troubleshooting](https://claude.ai/chat/2f014fc4-91d9-47d0-8d8a-b8d1ed9282cf#troubleshooting)](#troubleshooting)
7. [[Future improvements](https://claude.ai/chat/2f014fc4-91d9-47d0-8d8a-b8d1ed9282cf#future-improvements)](#future-improvements)

---

# What this document covers

Once the `root-app` is applied (see [[ArgoCD - Initial Setup](https://github.com/CherryClairette/Kube_Infra/wiki/ArgoCD-%E2%80%90-Initial-Setup)](https://github.com/CherryClairette/Kube_Infra/wiki/ArgoCD-%E2%80%90-Initial-Setup)), **Argo CD deploys everything else from Git**. This page documents the resulting platform, and how it has been configured step by step.

| Step | What | Argo CD application(s) | Defined in | 
|---|---|---|---|
| 1 | Gateway API CRDs | `gateway-api` | `argocd/components/gateway-api` | 
| 2 | Traefik ingress controller | `traefik` | `argocd/components/networking/traefik/values-dev.yaml` | 
| 3 | HTTP test route with a test app (`whoami`) - _TEMPORARY_ | `argocd-test-dev` and `traefik-gateway` (the shared `Gateway`) | `argocd/components/test`, `argocd/components/networking/gateway` |
| 4 | cert-manager and a Let's Encrypt **staging** issuer | `cert-manager-crds`, `cert-manager`, `cert-manager-config` | `argocd/components/cert-manager*` | 
| 5 | HTTPS: certificates, `ReferenceGrant`, HTTP to HTTPS redirect | `cert-manager-config`, `argocd-test-dev` | `argocd/components/cert-manager`, `.../test` | 
| 6 | Argo CD web UI through a `HTTPRoute` | `argocd-ui` | `argocd/components/argocd-ui` | 
| 7 | Sealed Secrets controller | `sealed-secrets` | `argocd/components/sealed-secrets` | 
| 8 | Harbor private container registry | `harbor-config`, `harbor` (plus the Gateway listeners and the certificate it needs) | `argocd/components/registry` | 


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
│   ├── gateway.yaml             # the application is named traefik-gateway
│   ├── cert-manager*.yaml
│   ├── argocd-ui.yaml
│   ├── sealed-secrets.yaml
│   ├── harbor-config.yaml
│   ├── harbor.yaml
│   ├── identity.yaml
│   ├── observability.yaml
│   ├── logging.yaml
│   ├── dashboard.yaml
│   ├── security.yaml
│   ├── storage.yaml
│   └── test/dev-test.yaml       # temporary test application
└── components/                  # what each application deploys
    ├── networking/              # Traefik values and the shared Gateway
    │   ├── traefik/values-{dev,prod}.yaml
    │   └── gateway/{base,overlays/{dev,prod}}/
    ├── registry/                # Harbor values and its own configuration
    │   ├── harbor/values-dev.yaml
    │   └── harbor-config/{base,overlays/dev}/
    └── <component>/{base,overlays/{dev,prod}}/
```

## Application tree (app-of-apps)

```mermaid
flowchart TB
    dev["git push<br/>(feature branch)"] --> git[("GitHub: Kube_Infra<br/>branch dev (main in prod)")]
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
        root --> c6b["traefik-gateway"]
        root --> c6c["harbor-config"]
        root --> c6d["harbor"]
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
| `traefik-gateway` | 30 | Kustomize (the shared `Gateway` and its listeners) | `traefik` |
| `harbor-config` | 35 | Kustomize (namespace, admin `SealedSecret`, routes) | `harbor` |
| `argocd-test-dev` | 40 | Kustomize, test app | `argocd-test-dev` |
| `harbor` | 40 | Helm chart `harbor` v1.19.4 + values from Git | `harbor` |
| `argocd-ui` | 50 | Kustomize (config, routes) | `argocd` |
| `identity`, `observability`, `logging`, `dashboard`, `security`, `storage` | none (default 0) | Placeholder `ConfigMap` | one namespace each |

## Sync waves: the order things are created

Waves apply **in ascending order**, so each layer is created after the previous one. The order matters because each layer needs the previous one:

```
-10  gateway-api:                                 the Gateway API CRDs must exist first
  0  cert-manager-crds:                           cert-manager's CRDs
 10  traefik, cert-manager and sealed-secrets:    the controllers*
 20  cert-manager-config:                         the issuer* needs cert-manager
                                                  (and its webhook*) running
 30  traefik-gateway:                             the Gateway needs Traefik's GatewayClass
                                                  and the certificates it references
 35  harbor-config:                               Harbor's namespace and admin secret (needs
                                                  sealed-secrets) before the chart starts
 40  argocd-test-dev, harbor:                     the test app's routes attach to the Gateway.
                                                  Harbor needs its secret, its routes and its
                                                  certificate
 50  argocd-ui:                                   the UI routes need the Gateway
                                                  and the certificate
```

Waves are used at two levels: between applications (the annotation on the `Application`, shown above) and inside an application (annotation on each manifest). Inside `cert-manager-config`, the issuer is at wave 20 and the certificates and the `ReferenceGrant` at 30. Inside the test app, the `Deployment` and `Service` are at 20 and the `HTTPRoute`s at 40.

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
| `ServerSideDiff=true` | Argo CD compares against a **dry-run** of the API server instead of raw text, so defaults added to CRDs and to list items do not show as drift. Used on `gateway-api`, `cert-manager-config`, `harbor-config` and `argocd-ui` |
| `IncludeMutationWebhook=true` | Also includes cert-manager's mutating webhook in that dry-run |
| `ignoreDifferences` with `RespectIgnoreDifferences=true` | Ignores chosen fields when comparing, and does not overwrite them when syncing. Used on `harbor` for secrets that the chart generates randomly at every render |

> [!TIP]
> Without `ServerSideDiff`, applications that contain CRDs or defaulted fields (Gateway API, the Gateway's listeners, cert-manager issuers) can stay `OutOfSync` forever even though nothing is wrong. See [[troubleshooting](https://claude.ai/chat/2f014fc4-91d9-47d0-8d8a-b8d1ed9282cf#troubleshooting)](#troubleshooting).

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

## Step 1: Gateway API (CRDs and concepts)

**Gateway API** is the Kubernetes standard to describe **how traffic enters the cluster and where it goes**. It replaces the older `Ingress` resource and separates responsibilities: the platform team owns the entry point, application teams own their routes. It only **describes** the rules. A controller (Traefik in our case) applies them.

> [!NOTE]
> Why Gateway API and not Ingress: it is the successor of `Ingress`, it is portable between controllers (no vendor annotations), it supports richer routing (headers, redirects, canary splits), and it lets us demonstrate **role separation** and cross-namespace access control (`ReferenceGrant`).

**Resources used in this project:**

| Resource | Role | Ours |
|---|---|---|
| `GatewayClass` | Which controller handles the traffic | `traefik` (created by the Traefik chart) |
| `Gateway` | The entry point: ports, protocols, hostnames, TLS certificates | `dev-traefik-gateway`, namespace `traefik`, one HTTP and one HTTPS listener per hostname |
| `HTTPRoute` | Routing rules: which hostname and path go to which Service | `whoami`, `argocd-https`, `harbor-https`, and one redirect (http to https) per hostname |
| `ReferenceGrant` | Allows a resource to reference an object in **another namespace** | `allow-traefik-gateway-tls` in `traefik-tls` |

```mermaid
flowchart TB
    gc["GatewayClass traefik<br/>which controller"] --> gw["Gateway dev-traefik-gateway<br/>entry point, 2 listeners per hostname"]

    subgraph tls["namespace traefik-tls"]
        cert["Certificates<br/>whoami-staging, argocd-staging, harbor"] --> sec["Secrets<br/>whoami-staging-tls, argocd-staging-tls, harbor-tls"]
        rg["ReferenceGrant<br/>allow-traefik-gateway-tls"]
    end
    gw -. "certificateRefs" .-> sec
    rg -. "allows access to" .-> sec

    r1["HTTPRoute whoami<br/>host app..."] -- "parentRef websecure" --> gw
    r2["HTTPRoute argocd-https<br/>host argocd..."] -- "parentRef websecure-argocd" --> gw
    r4["HTTPRoute harbor-https<br/>host harbor..."] -- "parentRef websecure-harbor" --> gw
    r3["Redirect HTTPRoutes<br/>port 80 to HTTPS"] -- "parentRef web, web-argocd, web-harbor" --> gw
    r1 --> s1["Service whoami"]
    r2 --> s2["Service argocd-server"]
    r4 --> s3["Service harbor"]
```

**Listeners of the Gateway** (file `argocd/components/networking/gateway/base/gateway.yaml`). Each exposed hostname gets one HTTP and one HTTPS listener. Other applications, such as Keycloak, add their own pair in the same way:

| Listener | Protocol and port | Hostname | TLS certificate | Routes allowed from |
|---|---|---|---|---|
| `web` | HTTP `8000` | `app.13.135.22.141.sslip.io` | none | All namespaces |
| `websecure` | HTTPS `8443` | `app.13.135.22.141.sslip.io` | `whoami-staging-tls` | All namespaces |
| `web-argocd` | HTTP `8000` | `argocd.13.135.22.141.sslip.io` | none | All namespaces |
| `websecure-argocd` | HTTPS `8443` | `argocd.13.135.22.141.sslip.io` | `argocd-staging-tls` | All namespaces |
| `web-harbor` | HTTP `8000` | `harbor.13.135.22.141.sslip.io` | none | All namespaces |
| `websecure-harbor` | HTTPS `8443` | `harbor.13.135.22.141.sslip.io` | `harbor-tls` | All namespaces |

> [!NOTE]
> Every listener uses `from: All` because the routes live in **other namespaces** (`argocd`, `argocd-test-dev`, `harbor`). With `from: Same`, a route outside `traefik` is refused (`Accepted: False`) and its application shows as `Degraded`.

> [!IMPORTANT]
> A listener's `port` is the **container port of a Traefik entrypoint** (`8000` for `web`, `8443` for `websecure`), **not** the port exposed to the Internet (80 and 443). A listener on port 80 is refused by Traefik.

**How the CRDs are installed.** The Gateway API resources are not built into Kubernetes. The `gateway-api` application installs the standard channel `v1.7.0` from the upstream release file, at **wave -10** so that the CRDs exist before anything uses them.

```bash
kubectl get crd | grep gateway.networking.k8s.io
kubectl get gatewayclass
kubectl get gateway -A
```

<img width="500" height="60" alt="Gateway API CRDs and the traefik GatewayClass accepted" src="https://github.com/user-attachments/assets/9864d78a-a7f8-499b-812b-db60228c6582" />


## Step 2: Traefik

**Traefik** is the ingress controller: pods that receive external traffic and apply the Gateway API rules. It supports Gateway API natively, and it has a simple Helm chart. It is deployed through a **multi-source Argo CD application**: chart `traefik` `42.3.2` from `https://traefik.github.io/charts` plus values from Git (`argocd/components/networking/traefik/values-dev.yaml`).

| Value | Meaning |
|---|---|
| `providers.kubernetesGateway.enabled: true` | Traefik reads Gateway API objects |
| `providers.kubernetesIngress.enabled: false` | The legacy `Ingress` provider is off |
| `gateway.enabled: false` | The chart does **not** create a `Gateway`. We define our own |
| `service.spec.type: NodePort` | Exposed on every node |
| `ports.web`: `port 8000`, `exposedPort 80`, `nodePort 30080` | HTTP entrypoint |
| `ports.websecure`: `port 8443`, `exposedPort 443`, `nodePort 30443` | HTTPS entrypoint |
| `deployment.podLabels`, `resources` | Recommended labels, CPU and memory requests and limits |

> [!NOTE]
> `externalTrafficPolicy` is left at its default (`Cluster`). With `Cluster`, any node's NodePort works wherever the Traefik pod runs, so Traefik does not have to be on `kube-1`. `Local` would only work if Traefik were pinned to `kube-1`.

```bash
kubectl -n traefik get pods,svc -o wide
kubectl -n traefik get svc traefik          # PORT(S) 80:30080/TCP,443:30443/TCP
```

<img width="800" height="60" alt="Traefik pod running and the NodePort service" src="https://github.com/user-attachments/assets/9fe04c29-ee7e-41e9-942e-098767102cd5" />

## Step 3: test application and HTTP route

> [!NOTE]
> This step exists to prove that the whole chain works: Git → Argo CD → Gateway API → Traefik → pod. **It is temporary.** It will be replaced by the real application ([[From the test app to the real application helm](https://claude.ai/chat/2f014fc4-91d9-47d0-8d8a-b8d1ed9282cf#from-the-test-app-to-the-real-application-helm)](#from-the-test-app-to-the-real-application-helm)).

The test application is `traefik/whoami`, a tiny server that echoes request details. It lives in `argocd/components/test` and contains a `Deployment` and `Service` (`whoami`), a `ConfigMap` and the two routes. The shared `Gateway` it attaches to is **not** part of it: it belongs to the `traefik-gateway` application (`argocd/components/networking/gateway`, wave 30). The test's dev overlay adds the prefix `dev-` to all names, and `dev-route-patch.yaml` points the routes at the Gateway `dev-traefik-gateway` in the `traefik` namespace. A Kustomize `nameReference` config keeps the `Service` name used by the routes in sync with the renamed Service.

Verify:

```bash
curl -ik https://app.13.135.22.141.sslip.io      # whoami output once the certificate is issued
curl -i  http://app.13.135.22.141.sslip.io       # 301 to HTTPS
```

<img width="1000" height="300" alt="whoami response in the browser or curl" src="https://github.com/user-attachments/assets/8beff9b9-3ec0-4c2b-9222-048d9624043a" />

## Step 4: cert-manager and the Let's Encrypt staging issuer

**cert-manager** requests, stores and renews TLS certificates automatically. This enables having HTTPS everywhere.

It is split into three Argo CD applications, one per layer. Each layer needs the previous one to exist, so they are deployed in order (waves) and diffed separately:

| Application | Wave | Layer | What it contains | Why it must come at this point |
|---|---|---|---|---|
| `cert-manager-crds` | 0 | **Vocabulary** | The CRDs only: they teach Kubernetes the new resource types (`Certificate`, `ClusterIssuer`, ...) | The API server rejects any `Certificate` or `ClusterIssuer` until its CRD exists |
| `cert-manager` | 10 | **Program** | The cert-manager pods: the controller, the webhook, and cainjector (gives the API server (kube-apiserver) the CA it needs to trust the webhook), with `config.enableGatewayAPI: true` and resource limits | It does the work, and needs the CRDs to know what to watch |
| `cert-manager-config` | 20 | **Settings** | Our own objects: `ClusterIssuer`, `Certificate` requests (the issued certs are stored in Secrets), `ReferenceGrant` | They are only accepted once the CRDs exist, and only acted on once the controller is running |

> [!NOTE]
> In short: **crds** defines *what* can be created, **cert-manager** is *who* acts on it, **config** says *what we actually want* (which issuer, which certificates).

```mermaid
sequenceDiagram
    participant A as Argo CD
    participant CM as cert-manager
    participant LE as Let's Encrypt staging
    participant T as Traefik

    A->>CM: ClusterIssuer and Certificate from Git
    CM->>LE: order for app.13.135.22.141.sslip.io
    LE-->>CM: challenge token
    CM->>T: temporary HTTPRoute for /.well-known/acme-challenge/token (listener web)
    LE->>T: GET http://app.13.135.22.141.sslip.io/.well-known/acme-challenge/token
    T-->>LE: the token
    LE-->>CM: signed certificate
    CM->>CM: store it in a Secret in namespace traefik-tls
```

The issuer (`letsencrypt-staging`) lists two HTTP-01 solvers, each with `gatewayHTTPRoute.parentRefs` pointing at the HTTP listeners of the Gateway (`web` and `web-argocd`), so the temporary challenge routes attach to the right port-80 listener.

> [!TIP]
> We start with the **staging** issuer: no strict rate limits, so mistakes are free. Its certificates are **not trusted by browsers** (expect a warning) until it is switched to the production issuer (`overlays/prod/clusterissuer-production.yaml`).
>
> **Harbor is the exception.** Its certificate uses the **production** issuer (`letsencrypt-production`, also defined in the `dev` overlay, with a single HTTP-01 solver for the Harbor hostname). The nodes pull images with containerd over HTTPS, and containerd does not trust the staging CA, so a staging certificate would make every image pull fail with `x509: certificate signed by unknown authority`.

```bash
kubectl get clusterissuer                     # letsencrypt-staging READY=True
kubectl get certificate,order,challenge -A    # Certificates READY=True, no pending challenge
```

<img width="600" height="100" alt="ClusterIssuer ready and certificates issued" src="https://github.com/user-attachments/assets/a59170d9-8f05-4fec-b409-7a455ae2b691" />

## Step 5: HTTPS (certificates, ReferenceGrant, redirect)

Certificates are created **explicitly** (`Certificate` objects) in a dedicated namespace, `traefik-tls`, instead of through annotations on the `Gateway`. Only that namespace holds the TLS private keys, which keeps them away from application namespaces and makes RBAC simple.

| Object | Namespace | Purpose |
|---|---|---|
| `Certificate whoami-staging` → Secret `whoami-staging-tls` | `traefik-tls` | TLS for `app.13.135.22.141.sslip.io` |
| `Certificate argocd-staging` → Secret `argocd-staging-tls` | `traefik-tls` | TLS for `argocd.13.135.22.141.sslip.io` |
| `Certificate harbor` → Secret `harbor-tls` (**production** issuer) | `traefik-tls` | TLS for `harbor.13.135.22.141.sslip.io` |
| `ReferenceGrant allow-traefik-gateway-tls` | `traefik-tls` | Allows the `Gateway` in `traefik` to read those Secrets (one entry per Secret) |

**Why a `ReferenceGrant`?** By default a resource may not reference an object in another namespace. The grant is the explicit permission, defined by the **owner of the Secret**.

**TLS is terminated at the Gateway.** Traefik decrypts HTTPS on the `websecure*` listeners (`mode: Terminate`) and talks plain HTTP to the backend Service. This is why Argo CD runs with `server.insecure: "true"` (step 6).

**HTTP to HTTPS redirect** is an `HTTPRoute` with a `RequestRedirect` filter (status `301`) attached to the port-80 listeners. It matches **by hostname**, so the more specific challenge routes that cert-manager creates still win and certificate issuance keeps working.

> [!WARNING]
> Do **not** enable the redirect at the Traefik entrypoint level (`ports.web.redirections`). It would redirect Let's Encrypt's HTTP-01 request too, and certificates would never be issued.

```bash
kubectl -n traefik-tls get certificate,secret
curl -ikL http://app.13.135.22.141.sslip.io      # 301, then the app over HTTPS
```

<img width="700" height="500" alt="Browser showing the staging certificate warning and the padlock details" src="https://github.com/user-attachments/assets/645680de-8e7f-4c8b-a1a5-5009367abe31" />

## Step 6: Argo CD web UI

The UI is exposed through the same Gateway at `https://argocd.13.135.22.141.sslip.io`. The `argocd-ui` application (wave 50, last) contains:

| Object | What it does |
|---|---|
| `ConfigMap argocd-cmd-params-cm` | `server.insecure: "true"`: `argocd-server` serves plain HTTP, TLS is handled by the Gateway |
| `ConfigMap argocd-cm` | `url`: the external URL, used for redirects and by OIDC |
| `Deployment argocd-server` (patch) | A pod annotation that changes when the config changes, to restart the server |
| `HTTPRoute argocd-https` | Hostname `argocd...` → Service `argocd-server:80`, on listener `websecure-argocd` |
| `HTTPRoute argocd-http-redirect` | `301` to HTTPS, on listener `web-argocd` |

> [!NOTE]
> To understand how ArgoCD itself was installed, go to [[Cluster provisioning with Ansible](https://claude.ai/chat/provisioning)](provisioning) and [[ArgoCD - Initial Setup](https://claude.ai/chat/initial)](initial).

At the moment, logging into ArgoCD is only possible through the `admin` user.

> [!IMPORTANT]
> We will soon implement **OIDC authentication on every tool, Argo CD and Harbor included**. The local `admin` account is a temporary bootstrap method, to be replaced by dex and Keycloak (steps aren't described here yet).

<img width="1200" height="700" alt="Argo CD UI: application graph of root-app" src="https://github.com/user-attachments/assets/fb33adb8-8bc9-460d-b05e-3551b0979e09" />

## Step 7: Sealed Secrets

Kubernetes `Secret`s are only base64-encoded, so they cannot be committed. **Sealed Secrets** solves it with asymmetric encryption:

```mermaid
flowchart LR
    dev["Developer<br/>kubeseal"] -- "encrypt with the<br/>controller PUBLIC key" --> ss["SealedSecret<br/>safe to commit"]
    ss --> git[("Git")]
    git --> argo["Argo CD"]
    argo --> ctrl["sealed-secrets-controller<br/>holds the PRIVATE key"]
    ctrl -- "decrypts" --> sec["Secret<br/>in the cluster only"]
```

- The **controller** (namespace `kube-system`, `v0.27.3`, with CPU and memory limits) generates a key pair. Only it can decrypt.
- `kubeseal` encrypts a secret with the **public** key into a `SealedSecret`, which **is safe to commit**.
- Argo CD syncs the `SealedSecret`, and the controller turns it into a normal `Secret`.

Use (from `kube-1`, with `kubeseal` matching the controller version):

```bash
kubectl create secret generic my-secret \
  --from-literal=password='CHANGE_ME' --dry-run=client -o yaml \
| kubeseal --controller-name sealed-secrets-controller \
           --controller-namespace kube-system --format yaml \
> my-sealed-secret.yaml          # we commit this file, never the plain Secret
```

A sealed secret is bound to its **name and namespace** by default (strict scope), so it cannot be reused elsewhere.

> [!CAUTION]
> **Back up the controller's private key.** If the cluster is rebuilt (which the defense demonstrates), a new controller generates a **new** key and every committed `SealedSecret` becomes impossible to decrypt. Export the key, store it **encrypted and outside Git** (the same way as the repository deploy key, see the README, *Private repository access*), and restore it before the controller starts:
> ```bash
> kubectl -n kube-system get secret \
>   -l sealedsecrets.bitnami.com/sealed-secrets-key=active -o yaml > sealed-secrets-key.yaml
> # encrypt it, store it outside Git, then delete the plain file
> ```

> [!NOTE]
> The first committed `SealedSecret`s are `harbor-admin` (the Harbor administrator password), `keycloak-secrets` and `dex-keycloak-client`. The application's database password will follow. Because Harbor and Keycloak now depend on them, the key backup above is no longer optional.

## Step 8: Harbor (private container registry)

**Harbor** is the private registry that stores the application image, and the cluster pulls from it. It is deployed by two Argo CD applications, split the same way as cert-manager: one for the Helm chart, one for our own objects.

| Application | Wave | Source | What it contains |
|---|---|---|---|
| `harbor-config` | 35 | Kustomize, `argocd/components/registry/harbor-config` | The `harbor` namespace, the `SealedSecret` `harbor-admin`, and the two `HTTPRoute`s |
| `harbor` | 40 | Helm chart `harbor` `v1.19.4` from `https://helm.goharbor.io` + values from Git (`argocd/components/registry/harbor/values-dev.yaml`) | Harbor itself: core, portal, registry, jobservice, nginx, database and cache |

`harbor-config` comes first so that the namespace and the admin secret exist when the chart's pods start.

Harbor also relies on objects that belong to other applications, because the entry point and the certificates are shared:

| Object | Application | Purpose |
|---|---|---|
| Listeners `web-harbor` and `websecure-harbor` | `traefik-gateway` | HTTP and HTTPS entry for `harbor.13.135.22.141.sslip.io` |
| `Certificate harbor` → Secret `harbor-tls` | `cert-manager-config` | TLS certificate, from the **production** issuer (see step 4) |
| Entry `harbor-tls` in the `ReferenceGrant` | `cert-manager-config` | Lets the Gateway read the Secret |
| Solver for the Harbor hostname in `letsencrypt-production` | `cert-manager-config` | HTTP-01 challenge on listener `web-harbor` |

**Main values** (`argocd/components/registry/harbor/values-dev.yaml`):

| Value | Meaning |
|---|---|
| `expose.type: clusterIP`, `expose.tls.enabled: false` | Harbor only creates an internal `Service` named `harbor` on port 80. TLS is terminated by Traefik at the Gateway, like Argo CD |
| `externalURL: https://harbor.13.135.22.141.sslip.io` | The public address Harbor announces. It must be `https`, because `docker login` follows the token URL it contains |
| `existingSecretAdminPassword: harbor-admin` | The administrator password comes from the `SealedSecret`, not from the chart default |
| `persistence.enabled: false` | Temporary storage, see the warning below |
| `trivy.enabled: false` | The vulnerability scanner is heavy and not needed yet |
| `resources` on every component | CPU and memory requests and limits |

> [!IMPORTANT]
> **Harbor on ARM nodes.** The nodes are ARM (`aarch64`). Chart `1.19.4` ships Harbor `2.15.4`, whose images only exist for amd64, so every pod crashed with `exec format error`. Multi-architecture images were added in Harbor `2.16.0`, and no chart carries that version yet. The values therefore pin the image tag of each component to `v2.16.0`. The internal cache is also overridden to `goharbor/valkey-photon`, because Harbor replaced Redis with Valkey and `redis-photon` is not published for `2.16`. These overrides must be removed once a chart with `appVersion` 2.16.0 or higher is released.

> [!NOTE]
> **Random secrets and `ignoreDifferences`.** The chart generates several secrets randomly each time it is rendered, so Argo CD would see drift forever. The `harbor` application ignores the fields `/data/secret`, `/data/CSRF_KEY`, `/data/REGISTRY_HTTP_SECRET` and `/data/JOBSERVICE_SECRET` of `Secret`s, and `RespectIgnoreDifferences=true` stops a sync from overwriting them.

> [!WARNING]
> **Storage is temporary.** Harbor currently uses `emptyDir` volumes, because no `StorageClass` exists yet. Pushed images and the Harbor database are **lost when a pod restarts**, including at the nightly shutdown. The target is a `PersistentVolume` backed by the shared EFS file system.

**Authentication.** Only the local `admin` account exists. **OIDC is not set up yet**, so no user can log in through Keycloak. Image pulls need no credentials for **public** projects (the default `library` project is public). A **private** project would need an `imagePullSecret` in each namespace that pulls from it.

The administrator password is generated once and sealed, so it never appears in Git:

```bash
kubectl create secret generic harbor-admin -n harbor \
  --from-literal=HARBOR_ADMIN_PASSWORD="$(openssl rand -base64 48 | tr -d '/+=\n' | cut -c1-32)" \
  --dry-run=client -o yaml \
  | kubeseal -o yaml > argocd/components/registry/harbor-config/base/sealed-harbor-admin.yaml
```

To read it back from the cluster:

```bash
kubectl -n harbor get secret harbor-admin -o jsonpath='{.data.HARBOR_ADMIN_PASSWORD}' | base64 -d
```

**Using the registry.** Log in with `docker login harbor.13.135.22.141.sslip.io --username admin`, create a project in the UI, then push an image named `harbor.13.135.22.141.sslip.io/<project>/<repository>:<tag>`. The image **must be built for arm64**, otherwise the pod starts and exits at once with `exec format error`:

```bash
docker buildx build --platform linux/arm64 \
  --tag harbor.13.135.22.141.sslip.io/<project>/<repository>:<tag> --push .
```

Verify:

```bash
kubectl -n harbor get pods                    # all Running and 1/1 (or 2/2 for registry)
kubectl get certificate -n traefik-tls harbor # READY=True
```

Then open `https://harbor.13.135.22.141.sslip.io`.

---

# From the test app to the real application (Helm)

The test app (`whoami`) only proves the chain works. We are later going to implement an application originally deployed with `docker-compose` (`sample-app-master`), to be converted and deployed by:

- creating a **Helm chart** for the application and use the **official chart for the database**;
- creating a **GitOps repository** (Kustomize) to deploy it;
- **automating** the deployment and **verify the application status** (sync and health) through the GitOps operator;
- keeping the **infrastructure** and the **application** in two separate repositories.

---

# Troubleshooting


These are the problems we actually met, with the fix.

| Symptom | Cause | Fix |
|---|---|---|
| App `OutOfSync` forever, logs say "partial sync operation ... successful" | Defaults added to CRDs by the API server or a webhook look like drift | Annotate the Application with `argocd.argoproj.io/compare-options: ServerSideDiff=true` (add `IncludeMutationWebhook=true` for cert-manager) |
| App `Unknown`, `ComparisonError ... additional properties 'podLabels' not allowed` | Helm values do not match the chart's schema | Put labels under `deployment.podLabels`. Test with `helm template` |
| `Deployment ... Duplicate value: "web"` after taking over a manual Helm release | The old Deployment has a port with the same name and a different number, merged by server-side apply | Delete the Deployment once and let Argo CD recreate it. Delete the old Helm release secrets (`sh.helm.release.v1.*`), never `helm uninstall` a release that owns CRDs |
| `Gateway` `Programmed: False` | Listener port is `80` or `443`, not a Traefik entrypoint port | Use `8000` (web) and `8443` (websecure) |
| CRD sync denied: `Installing CRDs with version before v1.5.0 is prohibited` | Git points to an older Gateway API than what is installed (`safe-upgrades` policy) | Set Git to the installed version or newer. Never delete the policy |
| `Cannot load CertificateRef ... secret not found` | Certificate not issued yet, or missing `ReferenceGrant` entry | `kubectl get certificate,order,challenge -A`, check the challenge and the grant |
| `curl http://<ip>` returns `301` | Expected HTTP to HTTPS redirect | `curl -ik https://<ip>` |
| App `OutOfSync` although `argocd app diff` is empty | Stale comparison, or the `ServerSideDiff` annotation is not on the live `Application` yet (`root-app` has not synced it) | Hard refresh the app, check `kubectl -n argocd get app <app> -o jsonpath='{.metadata.annotations}'` |
| App `Degraded`, an `HTTPRoute` shows `Accepted: False` (`NotAllowedByListeners`) | The route is in another namespace than the `Gateway`, and the listener has `allowedRoutes.namespaces.from: Same` | Set `from: All` on the listener, then check `kubectl describe httproute <name>` |
| Two `Gateway` objects, one with no Argo CD owner | A manual `Gateway` from an earlier test competes for the same hostnames | `kubectl get gateway -A -o custom-columns=NS:.metadata.namespace,NAME:.metadata.name,OWNER:.metadata.annotations.argocd\\.argoproj\\.io/tracking-id`, then delete the one with an empty `OWNER` after checking nothing references it |
| Harbor pods in `CrashLoopBackOff`, logs say `exec format error` | The images are amd64-only (Harbor older than 2.16) and the nodes are ARM | Pin the image tags to `v2.16.0` in `values-dev.yaml` (see step 8) |
| `harbor-database-0` or `harbor-redis-0` still on the old image and crashing after the values changed | A `StatefulSet` waits for a pod to be Ready before replacing the next one, so a crashing pod is never updated | Delete the two pods once: `kubectl -n harbor delete pod harbor-database-0 harbor-redis-0` |
| `harbor` application `OutOfSync` forever, or pods restarting at every refresh | The chart regenerates random secrets at each render | Keep the `ignoreDifferences` and `RespectIgnoreDifferences=true` settings on the application |
| Pod using a Harbor image: pull succeeds, container exits with code 255 | The image was pushed from an x86 machine, so it is amd64 | Rebuild with `docker buildx build --platform linux/arm64 --push` under a new tag |
| Image pull fails with `x509: certificate signed by unknown authority` | The registry certificate comes from the Let's Encrypt **staging** issuer, which containerd does not trust | Use the production issuer for the registry hostname |

---

# Future improvements

> [!NOTE]
> Everything runs in `dev`, so single replicas and staging certificates are acceptable as of today. This section lists what to fix before the platform is considered finished, ordered by priority.

| # | Item | Why it matters | Fix |
|---|---|---|---|
| 1 | **Sealed Secrets key is not backed up or restored** | A rebuild makes all committed `SealedSecret`s undecryptable | Export the key, store it encrypted outside Git, and restore it before the controller starts |
| 2 | **All Applications track the branch `dev` (`main` when in prod later)** | If the branch is deleted after merging, `root-app` and every app break | Switch `targetRevision` to `main` before the final delivery |
| 3 | **All Applications use `project: default`** | No restriction on repositories, namespaces or kinds | Create an `infra` `AppProject` |
| 4 | **Argo CD workloads have no resource limits** (upstream manifest) | The planned admission policy that enforces limits would reject them | Patch them, or exclude the `argocd` namespace from the policy |
| 5 | **Certificates are from the staging issuer** (except Harbor, which uses production) | Browsers show a warning. The defense needs to demonstrate HTTPS | Switch to the production issuer once the Gateway is final |
| 6 | **Hostnames and the public IP are hard-coded** in many manifests | A change of IP means editing many files | Use Kustomize `replacements` or a single variable |
| 7 | Single replica of Traefik, cert-manager, Cilium operator, Argo CD | Acceptable for dev. The brief requires redundancy for the **application** | Application replicas on different nodes ([[From the test app to the real application (Helm)](https://claude.ai/chat/2f014fc4-91d9-47d0-8d8a-b8d1ed9282cf#from-the-test-app-to-the-real-application-helm)](#from-the-test-app-to-the-real-application-helm)) |
| 8 | Sealed Secrets `v0.27.3` | Older release | Check for a newer release when convenient |
| 9 | No network policies | Optional hardening (bonus in the brief) | Cilium supports them |
| 10 | **The shared `Gateway` is named with the `dev-` prefix and still has a test label** | A shared singleton named per environment forces every route and the issuer to know `dev-traefik-gateway`. The `Gateway` also carries `part-of: gateway-api-test` | Drop the prefix from the Gateway overlay (rename the references in the routes and issuer in the same commit) and set `part-of: platform` |
| 11 | **Harbor storage is `emptyDir`** | Images and the Harbor database are lost at every pod restart and at the nightly shutdown | Create the EFS-backed `StorageClass`, then set `persistence.enabled: true` |
| 12 | **Harbor images are pinned to `v2.16.0` on top of chart `1.19.4`** | A chart and images from different versions can break on an upgrade | Remove the image overrides once a chart with `appVersion` 2.16.0 or higher is released |
| 13 | **Harbor has no OIDC and only the local `admin` account** | Shared administrator credentials, no per-user access | Connect Harbor to Keycloak, then create projects, robot accounts and RBAC roles |
| 14 | Harbor vulnerability scanning (`trivy`) is disabled | No image scanning before deployment | Enable it if the cluster has enough memory (optional bonus) |
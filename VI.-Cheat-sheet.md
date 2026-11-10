# Introduction

This page presents the different technologies that are used within this project and provides useful information about them. A cheat sheet that serves as a common knowledge base for everyone.

# Kubeadm

`kubeadm` is a Kubernetes tool used to create clusters that conform to best practices.

## Resources
- Kubernetes official documentation: https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/

# Cilium

## CNI

Cilium is a CNI (Container Network Interface) plugin: the component that gives Kubernetes pods their network connectivity (IP addressing, pod-to-pod and pod-to-service traffic) and enforces network policies.

## Added value

Compared to traditional CNIs (such as the AWS VPC CNI or Calico with iptables), Cilium is built on eBPF, which runs networking logic directly in the Linux kernel. This brings:

- **Performance and scalability**: no iptables rule explosion*, so it stays fast in large clusters.
- **Security**: identity-based policies that go beyond IP/port rules, including L7 (HTTP, gRPC, DNS) filtering and transparent encryption.
- **Observability**: built-in flow visibility and metrics through Hubble.
- **Portability**: same behavior across clouds and on-prem, which avoids lock-in to a provider-specific CNI.

On AWS (EKS), Cilium can run alongside or replace the VPC CNI, and it is the default CNI in EKS Anywhere.

## Resources

- Cilium official documentation: https://cilium.io/#observability

>[!note] 
> FOOTNOTE <br>
> \* _iptables is the Linux kernel's traditional packet-filtering framework, and kube-proxy uses it to route traffic to Services. Rules are evaluated sequentially, so latency and update time grow with the number of Services and endpoints. eBPF uses hash-map lookups instead, so the cost per packet stays roughly constant._

# Ansible

Ansible is an open-source automation tool for configuring servers, deploying applications and orchestrating infrastructure. By describing the desired state in YAML files, Ansible applies it to our machines.

It therefore enables the concept of Infrastructure as Code (IaC)

## How it works

Ansible works as follows:

- **Inventory**: a list of the machines to manage.
- **Playbooks**: YAML files describing what should be done, as an ordered list of tasks.
- **Modules**: the building blocks used by tasks (install a package, copy a file, start a service, ...).
- **Execution**: from a control node, Ansible connects to the targets over SSH, runs the modules, and removes them afterwards. Nothing needs to be installed on the targets.
- **Idempotence**: running a playbook several times gives the same result*, so it is safe to re-run.

Example of a playbook task:

```yaml
- name: Ensure nginx is installed
  ansible.builtin.package:
    name: nginx
    state: present
```

On AWS, Ansible can provision resources (EC2, VPC, IAM, etc.) through the `amazon.aws` collection, and configure the instances afterwards. For Kubernetes, the `kubernetes.core` collection allows for the management of cluster resources and Helm charts.

## Resources

- Official Ansible documentation: https://docs.ansible.com/projects/ansible/latest/index.html

>[!note]
> FOOTNOTE <br>
> \* Idempotence means a task only changes what is not already in the desired state. For example, "ensure nginx is installed" does nothing if nginx is already there, instead of reinstalling it.

# Argo-CD

Argo CD is a **GitOps** tool for Kubernetes. It runs inside the cluster, watches a Git repository and keeps the cluster in sync with what is declared there. Git is the single source of truth: to change the cluster, you change Git.

## How it works

1. The **desired state** is stored in Git (YAML, Kustomize or Helm).
2. Argo CD renders the manifests and **compares** them with the live cluster.
3. Each application gets a status: `Synced` or `OutOfSync`, and `Healthy`, `Progressing` or `Degraded`.
4. A **sync** applies the differences, on request or automatically.

An **Application** links a Git source (repository, branch, path) to a destination (cluster, namespace). A root Application can deploy other Applications ("app of apps").

> [!TIP]
> With automated sync, `selfHeal` reverts manual changes on the cluster, and `prune` deletes resources removed from Git.

## Three ways to use it

| Method | Description |
|---|---|
| **Plain manifests** | Argo CD applies the YAML files of a folder as they are. |
| **Kustomize** | A shared base plus overlays that patch what differs. |
| **Helm chart** | A packaged application configured with values. |

## Resources

- A straightforward video giving an overview of ArgoCD (5min). Pick this if you don't have much time: https://youtu.be/p-kAqxuJNik?si=Wfez_IUEEBvZmp6s
- A follow along lab to understand 3 different ways of using Argo-CD for GitOps (basic, kustomize, helm charts): https://youtu.be/yj4O0wwkMQI?si=iDv-F3gN4aPwCXfF

# Traefik, Gateway API and cert-manager

Together, these components expose the applications of the cluster to the outside, securely over HTTPS.

| Component | Role |
|---|---|
| **Traefik** | The ingress controller: receives external traffic and forwards it to the right service |
| **Gateway API** | The Kubernetes standard used to describe how traffic gets in and where it goes |
| **cert-manager** | Obtains and renews the TLS certificates (from Let's Encrypt) for HTTPS |

## How they work together

```mermaid
flowchart TB
    user["Browser<br/>https://app.203-0-113-10.sslip.io"]
    dns["sslip.io<br/>name resolves to 203.0.113.10"]
    le["Let's Encrypt"]

    subgraph cluster["Kubernetes cluster"]
        traefik["Traefik<br/>(Gateway)"]
        route["HTTPRoute<br/>hostname and path rules"]
        svc["Service"]
        pods["Pods"]
        cm["cert-manager"]
        secret["Secret<br/>TLS certificate"]
    end

    user -- "1. resolves the name" --> dns
    user -- "2. HTTPS request<br/>(public IP of kube-1, NodePort)" --> traefik
    traefik --> route --> svc --> pods
    cm -- "requests a certificate" --> le
    le -. "challenge" .-> traefik
    cm -- "stores it in" --> secret
    secret -. "used by" .-> traefik
```

1. The browser resolves the hostname to the public IP of `kube-1`, and sends an HTTPS request to Traefik.
2. Traefik applies the Gateway API rules (`Gateway`, `HTTPRoute`) and forwards the request to the right service and pods.
3. cert-manager gets the certificate that Traefik uses for HTTPS, and keeps it renewed.

## sslip.io domains

sslip.io is a free public DNS service: **any hostname that contains an IP address resolves to that IP**. No DNS record has to be created.

| Hostname | Resolves to |
|---|---|
| `app.203.0.113.10.sslip.io` | `203.0.113.10` |
| `grafana.203-0-113-10.sslip.io` | `203.0.113.10` |

Each tool gets its own subdomain, simply by changing the prefix.

> [!NOTE]
> Only `kube-1` has a stable public IP, so only its address is used in hostnames. The workers' public IPs change at every restart.

## Traefik

Services in Kubernetes are only reachable from inside the cluster by default. An **ingress controller** is a component, running as pods, that receives traffic from outside and routes it to services according to rules (hostname, path). So overall, an ingress controller is a reverse-proxy specialized for kubernetes.

Traefik is an ingress controller (NGINX and Envoy are others). It reads the Gateway API resources and configures itself automatically. In this project, it is exposed with a NodePort on the public IP of `kube-1`.

### Middlewares

A **middleware** is a processing step that Traefik applies to a request *before* it reaches the service. Typical uses are redirecting HTTP to HTTPS, rate limiting, adding headers, basic authentication, and delegating authentication to an external service. Middlewares are Traefik resources (a CRD: Custom Resource Definition), attached to an `HTTPRoute` as a filter.

**In our case**, the `forwardAuth` middleware can protect an application with Keycloak:

1. Traefik asks an authentication service whether the request is allowed.
2. If the user has no valid session, the service redirects them to the identity provider (Keycloak, through dex) to log in.
3. Once logged in, the request goes through to the application.

This is useful for tools that have no login of their own, such as the Prometheus UI or the web app we will be deploying. Tools with built-in OIDC support (Grafana, Argo CD, Headlamp) can connect to Keycloak directly.

> [!NOTE]
> The open-source version of Traefik has no built-in OIDC login. `forwardAuth` needs a separate component that speaks OIDC, such as oauth2-proxy.

### Metrics with Prometheus

Traefik can expose metrics in Prometheus format: number of requests, response codes and latency, per route and service. Prometheus collects them automatically (kube-prometheus-stack discovers them through a `ServiceMonitor`), and Grafana can then display them in dashboards and alert on errors or slow responses.

## Gateway API

Gateway API is the Kubernetes standard to describe **how traffic enters the cluster and where it goes**. It is the successor of the older `Ingress` resource. Its purpose:

- **Separate responsibilities:** the platform team manages the entry point, application teams manage their own routes.
- **Stay portable:** the same resources work with any compatible controller, without controller-specific annotations.
- **Route in richer ways:** match on headers, or split traffic between versions for canary releases.

| Resource | Describes |
|---|---|
| `GatewayClass` | Which controller handles the traffic (here, Traefik) |
| `Gateway` | The entry point: ports, protocols and TLS certificate |
| `HTTPRoute` | The routing rules: which hostname and path go to which service |

Gateway API only **describes** the rules. A controller such as Traefik is what applies them.

> [!NOTE]
> The Gateway API resources are not built into Kubernetes. Their CRDs must be installed separately, before Traefik can use them.

## cert-manager

cert-manager automates TLS certificates in Kubernetes. It requests a certificate, stores it in a Secret used by the Gateway, and renews it before it expires.

### Let's Encrypt

Let's Encrypt is a free certificate authority whose certificates are trusted by browsers. Its certificates are short-lived (currently 90 days), so renewal has to be automatic, which is what cert-manager provides.

### What is a challenge?

Before issuing a certificate, Let's Encrypt must be sure that you control the domain. It does this with a **challenge**: it asks you to prove control by publishing something only the owner of the domain could publish, then checks it. cert-manager performs this automatically.

| Challenge | How it works | Usable here? |
|---|---|---|
| **HTTP-01** | Let's Encrypt requests a URL on port 80 of your domain | Yes |
| **DNS-01** | cert-manager creates a DNS record through a DNS provider API | No, sslip.io has no API |

> [!IMPORTANT]
> HTTP-01 requires that the internet can reach your ingress on **port 80**. Check how the public ports map to your Traefik NodePorts, otherwise certificates will never be issued.

> [!TIP]
> Start with the Let's Encrypt **staging** issuer. It has no strict rate limits, so mistakes cost nothing, but its certificates are not trusted by browsers. Switch to the production issuer once everything works.

## Resources
- Traefik in 100 seconds: https://youtu.be/6RxygMfEECI?si=4SVz5x-Sc0BJmbLA
- A follow along lab video to understand Gateway API, very well explained and complete (40min): https://youtu.be/q76XVCTDZCY?si=7yGXQklBdnmhV2Xt

# OIDC (OpenID Connect)

OIDC is a standard that lets an application **delegate user login to a central identity provider** instead of managing its own passwords. It enables **single sign-on (SSO)**: one account and one login for all the tools.

It builds on OAuth 2.0 (which handles *authorisation*) and adds *authentication*: a verified proof of who the user is.

## Who is involved

| Role | Description | In this project |
|---|---|---|
| **Identity provider (IdP)** | Stores the users and verifies their login | Keycloak, reached through dex |
| **Client application** | The tool the user wants to access | Grafana, Argo CD, Headlamp, `kubectl` |
| **User** | The person logging in | Team members |

## How it works

1. The user opens an application (for example Grafana).
2. The application redirects the user to the identity provider.
3. The user logs in there.
4. The provider sends back an **ID token** containing the user's identity (name, email, groups).
5. The application trusts the token and grants access, based on the user's groups.

> [!TIP]
> Groups in the token are what allows access control: for example, only members of an `admins` group get admin rights in Argo CD or Kubernetes (RBAC: Role Based Access Control).

### Example login flow

```mermaid
sequenceDiagram
    autonumber
    actor User as User (browser)
    participant App as Web app (e.g. Grafana)
    participant KC as Keycloak (identity provider)

    User->>App: Open the page
    App-->>User: Not logged in, redirect to Keycloak
    User->>KC: Log in (username and password)
    KC-->>User: Redirect back to the app with a one-time code
    User->>App: Send the code
    App->>KC: Exchange the code for tokens (server to server)
    KC-->>App: ID token (identity and groups)
    App-->>User: Token verified, page displayed
```

## OIDC vs SAML

SAML is an older standard with the same goal, widely used in enterprise environments. It relies on XML, while OIDC uses lightweight JSON tokens (JWT), which makes it simpler and better suited to modern tools and to Kubernetes.

> [!NOTE]
> We use **OIDC**, which the Kubernetes API server supports natively.

## Resources
- A quick and thorough comparison between SAML & OIDC (15min): https://www.youtube.com/watch?v=ApStxeFJfJk

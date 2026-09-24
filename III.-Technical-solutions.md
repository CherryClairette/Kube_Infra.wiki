# Selected stack

| Expose  | Manage | Observe | Log | Ship | Store | Secret |
|-------|-----|-------|-------|-----|-------|------|
| Gateway API | Headlamp  | Kube-Prometheus | Loki | ArgoCD  | AWS EFS | Sealed secret |

# Expose

Below is a recap of the key differences between the `Ingress` and `Gateway API` solutions for exposing Kubernetes clusters and managing traffic:

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/339076e6-123b-4bfb-9d8e-83e6b3a32179" />

*Source: [Ingress vs Gateway API](https://konghq.com/blog/engineering/gateway-api-vs-ingress)* 

## Ingress

*Ingress-NGINX is deprecated starting March 2026. Future updates will now go directly to [Gateway-API](#gateway-api).*

Using Ingress-Nginx could create the risk of "unpatched CVEs, API drift with newer Kubernetes releases, and degraded compatibility with evolving networking primitives".

> [!warning]
> It is highly advised to move to [Gateway-API](#gateway-api) which is more recent and is supposed to act as a replacement to Ingress-NGINX.
> 
> See [Ingress-NGINX Retirement](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/)

## Gateway API

"Gateway API is a family of API kinds that provide dynamic infrastructure provisioning and advanced traffic routing." - see [Gateway-API official documentation](https://kubernetes.io/docs/concepts/services-networking/gateway/)

This solution is `role-oriented` and based on a `resource model`.

## Why we chose Gateway API
We chose Gateway API because it provides a more modern and sustainable approach to exposing services and managing traffic in Kubernetes.
- Gateway API is the modern Kubernetes networking model (Ingress successor).
- Uses separate resources such as Gateway and HTTPRoute, making configurations clearer and easier to manage.
- It's role-oriented model separates infrastructure management from application routing.

# Observe

Here is a good overview describing the key differences between Kube-Prometheus and VictoriaMetrics for monitoring and collecting metrics: [Prometheus vs VictoriaMetrics](https://omarghader.github.io/prometheus-vs-victoriametrics-comparison-performance-storage-query-language/).

This is another good source for comparing the two solutions: [More detailed comparison between Kube-Prometheus and VictoriaMetrics](https://www.pistack.xyz/posts/2026-04-30-k8s-monitoring-operators-kube-prometheus-victoriametrics-opentelemetry-guide/).

Both solutions use Grafana for visualization.

## Kube-Prometheus

- Compaction based storage which makes it slower than VictoriaMetrics (focuses on reorganizing files to improve read and write actions)
- Comes bundled with Grafana for visualization (dashboards): This would be the easiest solution to setup and is the most widely adopted one. 
- It's the Kubernetes standard for observability

> [!note]
> How to setup Kube-Prometheus in Kubernetes: [Kube-Prometheus setup](https://devopscube.com/setup-prometheus-helm-chart/).

## VictoriaMetrics

- Merge-based storage so it is faster than Kube-Prometheus (merges smaller files into bigger ones)
- Consumes less resources and faster: Can be a good solution if we are tight on AWS credits?
- Can also ingest more data, but is that really needed taking into account the size of the project?

> [!note]
> How to setup VictoriaMetrics in Kubernetes: [VictoriaMetrics Kubernetes setup](https://docs.victoriametrics.com/guides/k8s-monitoring-via-vm-cluster/).

# Manage
Here is an official [migration guide](https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/) from Kubernetes Dashboard to Headlamp.
<img width=600" height="300" alt="image" src="https://github.com/user-attachments/assets/30b2b2d5-44a5-4eff-856b-e8cfec4671a2" />


## Kubernetes Dashboard
In the [Kubernetes Dashboard documentation](https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/), it is said that the project has been archived and is no longer actively maintained. For new installations, consider using Headlamp.

## Headlamp
It this an open source Kubernetes UI tool, and it doesn't abstract away the yaml files and more aligned with how actually the engineers use Kubernetes. The [Headlamp official docs](https://headlamp.dev/docs/latest/) is well-written.

# Ship
## FluxCD
[FluxCD](https://fluxcd.io/) is a set of continuous and progressive delivery solutions for Kubernetes that are open and extensible. It follows a modular architecture, you need to install Source Controller, Kustomize Controller, etc., separately.

## ArgoCD
[ArgoCD](https://argo-cd.readthedocs.io/en/stable/) is a declarative, GitOps continuous delivery tool for Kubernetes. It is more out of box because it's installation can be done with a single YAML, and the UI and API are deployed together.


# Secret

## Sealed secret

It is good for small team, single cluster, pure GitOps.

## External secret

External services such as Vault, so we need to pay for it.

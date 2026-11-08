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
|---|---|---|
| **Plain manifests** | Argo CD applies the YAML files of a folder as they are. |
| **Kustomize** | A shared base plus overlays that patch what differs. |
| **Helm chart** | A packaged application configured with values. |

## Resources

- A straightforward video giving an overview of ArgoCD (5min). Pick this if you don't have much time: https://youtu.be/p-kAqxuJNik?si=Wfez_IUEEBvZmp6s
- A follow along lab to understand 3 different ways of using Argo-CD for GitOps (basic, kustomize, helm charts): https://youtu.be/yj4O0wwkMQI?si=iDv-F3gN4aPwCXfF
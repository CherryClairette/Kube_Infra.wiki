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
> FOOTNOTE
>
> \* _iptables is the Linux kernel's traditional packet-filtering framework, and kube-proxy uses it to route traffic to Services. Rules are evaluated sequentially, so latency and update time grow with the number of Services and endpoints. eBPF uses hash-map lookups instead, so the cost per packet stays roughly constant._
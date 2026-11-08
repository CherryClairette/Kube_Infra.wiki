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
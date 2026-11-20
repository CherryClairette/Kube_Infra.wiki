# 0. Source Code
If you are really really interested in how exactly Kubernetes works, here is the [source code](https://github.com/kubernetes/kubernetes/tree/master). I mean why not spending time just go through for example how `kubectl apply` is created, be as geek as you want.


# 1. Official Documentation
No matter how many fancy tutorials you've watched on Youtube, great blogs on Kubernetes. This is always the [source of truth](https://kubernetes.io/docs/home/), the ultimate thing, your last resort when you are stuck on understanding an error message, or your pod isn't up, or whatever that situation might be.


# 2. Youtube
## TechWorld with Nana

I found this Youtube channel is great for beginner with illustrations, you got the option between [a four hours full course ](https://www.youtube.com/watch?v=X48VuDVv0do), and [an hour long crash course](https://www.youtube.com/watch?v=s_o8dwzRlu4). These tutorials are made four or fives year ago but they are great to start with, to have a mental model of what Kubernetes is.


# 3. Blogs and Labs

Great general guide of Kubernetes [learning resource](https://kodekloud.com/blog/kubernetes-tutorial-for-beginners-2025/), and they also have a free [lab](https://kodekloud.com/studio/labs/kubernetes)!

A detailed [learning path](https://www.k8s.guide/resources/learning-paths/).


# 4. Kubernete's General Cluster Architecture

```mermaid
flowchart TD

    A[Kubernetes Cluster]

    A --> B[Node 1 : Control Plane Node]
    A --> C[Node 2 : Worker Node]

    B --> B1[kube-apiserver]
    B --> B2[kube-scheduler]
    B --> B3[kube-controller-manager]
    B --> B4[etcd]

    C --> C1[kubelet]
    C --> C2[kube-proxy]
    C --> C3[Pods]
```
Kubernetes cluster is a group of machines working together as one system.

Each of these nodes (machines) have roles. They are connected therefore they communicate over the same network like a LAN.

A node can be :
* a worker node,
* a control-plane role,
* **both at the same time**!!

**Control Plane** node manages the cluster through this connection. It decides things like where pods should run, whether something has failed, and what the desired state of the cluster is.

**Worker** node then does the actual work. Runs pods, makes sure the assigned pods are actually running and handles networking for those pods.

Kubernetes Execution Flow :

```mermaid
flowchart TD
    A[Control Plane]
    B[Worker Node]
    C[Pod]
    D[Container]
    E[Application]

    A -->|decides where the Pod runs| B
    B --> C
    C --> D
    D --> E
```

### What is going on inside the Control Plane Node?

```mermaid
flowchart TD
    A[Control Plane Node]

    A --> B[kube-apiserver]
    A --> C[kube-scheduler]
    A --> D[kubelet]
    A --> E[etcd]
    A --> F[kube-controller-manager]
```

**1. kube-apiserver** runs on Control Plane Node and receives Kubernetes requests and is the central communication point of the cluster.

Where does these requests come from?
* kubectl
* scheduler
* controllers
* kubelet

Which we will get to. But just as a general understanding, kube-apiserver **is the central communication point of the cluster.**

***

**2. kube-scheduler** decides which node should run a ✨new Pod✨

Ex : Kubernetes needs to create Pod A.
The **scheduler** looks at the available nodes:

* Worker Node 1
* Worker Node 2
* Worker Node 3

and decides where the Pod should go. It does not start the Pod itself.

***

**3. kubelet** is the component that actually makes sure the Pod starts.

The kubelet doesn't create the container by itself. It works with the container runtime (such as **_containerd_**) to actually start the containers.
The kubelet also keeps checking the Pod and reports the Pod's status back to **kube-apiserver**.
Then the **kube-apiserver** updates cluster's stored state in **etcd**.

**Why have kubelet inside a Control Plane Node???**
* [TO BE CONTINUED]

***

**4. etcd** is the database of Kubernetes cluster.

**kube-controller-manager** needs to remember things like:
* which Pods should exist
* which node a Pod is assigned to
* which Deployments exist
* Services
* ConfigMaps
* Secrets
* node information
* the current state of the cluster

Therefore these important informations are stored in etcd.

**kube-apiserver** is the component that reads from and writes to the etcd.

***

**5. kube-controller-manager** then notice the difference of the desired state vs. the actual state since it constantly checks.

Constantly asks **kube-apiserver** to get the information from **etcd**.

For example, if etcd says:

Desired: 3 Pods
Actual: 2 Pods

![alt](https://media.giphy.com/media/v1.Y2lkPWVjZjA1ZTQ3MGZ6Mnowb2hiOHF1Z3g5amY3dHQwYThhMmpzaXNsb3dteWZnMm0yMCZlcD12MV9naWZzX3RyZW5kaW5nJmN0PWc/kg4yoaDX9TEZraB4qb/giphy.gif)

****

# 5. Vocabulary
- **Cluster :** A cluster is a group of machines that are connected, working together.

Ex:
```mermaid
flowchart TD
    A[Kubernetes Cluster]
    A --> B[Node 1]
    A --> C[Node 2]
    A --> D[Node 3]
```

- **Node :** A Node is one machine in the cluster. (ex: a vm)
- **Pod :** Pod is the container running your application inside a node. But is not limited to one container, it can contain multiple containers. 
- **Control Plane :** The Control Plane is the brain of Kubernetes.
- **Worker Node :** A Worker Node is where your applications normally run.
- **kubelet :** A Kubernetes program, running on every Node to make sure the Pods assigned to this Node actually run.
- **kube-apiserver :** Everything communicates through it. It receives requests (`kubectl`, controllers, kubelets), checks them, and stores the objects in etcd, the cluster's database.
- **Resource :** A **type** of thing the API knows about (ex: `Deployment`, `Service`, `Gateway`). Also called a *kind*. A **CRD** (CustomResourceDefinition) adds a new resource type.
- **Object :** One **instance** of a resource, stored in the cluster (ex: the Deployment named `traefik`). You describe the desired state in its `spec`; Kubernetes reports the actual state in its `status`.
- **Webhook :** An HTTP call the API server makes to another program before saving an object. A *mutating* webhook can modify the object (ex: add defaults); a *validating* webhook can only accept or reject it.
- **Service :** A Kubernetes object that gives a set of Pods one **stable IP, DNS name and port**, and load-balances between them. It runs nothing itself. Types: `ClusterIP` (inside the cluster), `NodePort` (also opens a port on every Node), `LoadBalancer`.
- **Application (app) :** Not a Kubernetes object. It is the software you run, usually made of several objects (Deployment, Pods, Service, ...).

> [!NOTE]
> Resource vs object: `Service` is a resource, the `traefik` Service is an object.

The following is inside Control Plane : 
- **kube-apiserver :** Everything communicates through it.
- **etcd :** Kubernetes' database (source of truth).
- **kube-scheduler :** scheduler decides which node should run a pod.
- **kube-controller-manager :** Controllers constantly compare desired state vs. actual state of a pod.
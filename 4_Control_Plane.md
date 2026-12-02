# Control Plane
The control plane in Kubernetes is the set of components responsible for managing the overall state of the cluster.

The control plane consist of:

```Kube-apiserver```: This is the API server that exposes the Kubernetes API. I
It is the front-end for the Kubernetes control plane. 

- Main entry point to the control plane (acts like a front-end).
- Accepts and processes RESTful API calls (from kubectl, other components, etc.).
- Validates requests, and updates the cluster state in etcd.
- Is stateless – can be scaled horizontally (multiple instances for HA).


```etcd```: This is a distributed key-value store that stores the cluster's configuration data,
representing the overall state of the cluster. The etcd database is used as the single source of truth for the entire cluster.
etcd is considered as the cluster brain 
- what resources are available
- Did the cluster state changed.
- Application deployment state.
- Only the application data is not stored in ETCD.
-  Even if a pods dies, etcd redirects to create a new Pod in the same worker node.
Note:- Kubernetes wont take the backup of etcd, it is advised to take the backup of etcd and store in remote-storage.

```Kube-scheduler```: The scheduler is responsible for determining where to run newly created Pods based on factors such as resource requirements, node affinity, 
and anti-affinity rules. It assigns Pods to suitable worker nodes.

- Node affinity ::- means "I prefer or require my pod to run on nodes that have specific labels"
Affinity: Run GPU workloads only on nodes with GPU (node-type=gpu)

- Node Anti-Affinity ::- I prefer or require not to run my pod on nodes with certain labels.
  
```Controller Manager```:
The Controller Manager in Kubernetes is like the brain behind the scenes that keeps everything running as expected. It's responsible for monitoring the cluster state and taking action to make sure it matches the desired state defined in the specs (like Deployments, ReplicaSets, etc.).
```bash
Controller | What it Does
Node Controller | Watches node health, handles unresponsive nodes.
Replication Controller | Ensures the correct number of pod replicas are running.
Deployment Controller | Manages rolling updates and rollbacks.
Namespace Controller | Cleans up resources in deleted namespaces.
Service Account Controller | Creates default service accounts and tokens.
Job/TTL Controller | Handles cleanup of completed jobs and TTL-based cleanup.
Endpoint Controller | Manages the endpoint objects tied to services.
```

Master nodes requires less resources(CPU|RAM|Storage) compared to worker nodes.



## CNI 
CNI (Container Network Interface) is the Kubernetes networking framework that assigns IP addresses and enables communication between Pods, Nodes, Services, and external networks through a pluggable networking solution such as Calico, Cilium, OVN-Kubernetes, or AWS VPC CNI.

### Common CNI plugins
```bash
CNI	Description
Calico	        Most popular, supports Network Policies
Cilium	        eBPF-based, high performance
Flannel	        Simple networking solution
Weave           Net	Easy setup networking
Amazon VPC CNI	Used in AWS EKS
OVN-Kubernetes	Used in OpenShift
Antrea	        VMware-backed networking
Canal	          Flannel + Calico
```

### aws-node

aws-node is the Amazon VPC CNI plugin running in your EKS cluster.

The aws-node component is responsible for:
- Allocating IP addresses to Pods
- Managing Elastic Network Interfaces (ENIs)
- Configuring routes
- Connecting Pods to your VPC network
- Supporting Security Groups for Pods (if enabled)

Without aws-node, Pods cannot receive IP addresses and will remain in a pending/not-ready state

Consider an example a VPC Subnet: 10.0.1.0/24

```bash
ENI
├── 10.0.1.100 (Primary)
├── 10.0.1.101
├── 10.0.1.102
├── 10.0.1.103
└── 10.0.1.104
```

Pods Received the IP address
```bash
Pod-1 -> 10.0.1.101
Pod-2 -> 10.0.1.102
Pod-3 -> 10.0.1.103
```

### Biggest advantage is , Pods can directly communicate with:
- EC2 instances
- RDS databases
- Load Balancers
- On-premises networks (via VPN/Direct Connect) and Other Pods
without additional encapsulation or overlay networking.


```In EKS with the default Amazon VPC CNI (aws-node), Pods get real IP addresses from the VPC subnet```

```bash
kubectl get ds -n kube-system
NAME       DESIRED   CURRENT   READY
aws-node   10        10        10
```

### Here is the process
```bash
Pod Created
    ↓
aws-node
    ↓
Assign VPC IP Address
    ↓
Configure Networking
    ↓
Pod can communicate
```

### Few commands associated with AWS node
```bash
kubectl get pods -n kube-system -l k8s-app=aws-node
kubectl describe pod <aws-node-pod> -n kube-system
## Look for 
aws-node
aws-eks-nodeagent
```

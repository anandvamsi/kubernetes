# VPC CNI

VPC CNI (Virtual Private Cloud Container Network Interface) is the networking plugin used by Amazon EKS that allows Kubernetes Pods to receive real IP addresses from your AWS VPC subnet.
VPC CNI is the EKS networking component (aws-node) that assigns AWS VPC IP addresses directly to Kubernetes Pods, allowing them to communicate using native AWS networking without an overlay network.

aws-node is the Daemon set that implements VPC-CN
```bash
kubectl describe daemonset aws-node -n kube-system
```

## In EKS with VPC CNI:

- A worker node starts in a VPC subnet.
- The VPC CNI attaches secondary IP addresses (or prefixes) to the node's Elastic Network Interface (ENI).
- When a Pod is created, it is assigned one of those VPC IP addresses.
- The Pod becomes directly routable within the VPC.

```bash
VPC Subnet: 10.0.1.0/24

Node EC2 Instance
├── ENI
│   ├── 10.0.1.10 (primary)
│   ├── 10.0.1.11
│   ├── 10.0.1.12
│   └── 10.0.1.13
│
├── Pod A -> 10.0.1.11
├── Pod B -> 10.0.1.12
└── Pod C -> 10.0.1.13
```

## Command to describe the information on addon
```bash
aws eks describe-addon \
  --cluster-name my-cluster \
  --addon-name vpc-cni
```

## Issue IP address Limitation
A node can host only as many pods it has available IPs.
Up to 3 ENIs
Up to 6 secondary IPs per ENI

```AWS counts the primary IP on each ENI in that limit.```

```bash
1 Primary IP
5 Secondary IPs available for Pods
3 ENIs × 5 Pod IPs = 15 Pod IPs
```

### Kubernetes reserves some capacity
EKS calculates a recommended maximum number of Pods (maxPods) for each instance type.
For a t3.medium, the default max Pods is typically with 17 pods



### To know the status capacity of the node

```bash
kubectl get node <node-name> -o jsonpath='{.status.capacity.pods}'
kubectl describe node <node-name> | grep -A5 Allocatable
```

### Here are some rough numbers for other types of instances
```bash
t3.small → ~11 Pods
t3.medium → ~17 Pods
t3.large → ~35 Pods
```
Here is the Max pod formula 
```bash
maxPods = (Number of ENIs × (IPv4 addresses per ENI - 1)) + 2
```

## Networking Policies
Network Policies are one of the key mechanisms used to implement micro-segmentation inside a cluster, ensuring each application component can only talk to the services it truly needs.

Network Policy is a resource that controls which pods can communicate with other pods, namespaces, or external endpoints.
```Think of it as a firewall for Pods```

## Why use Network Policies?
For example:
- Frontend pods should talk to Backend pods.
- Backend pods should talk to Database pods.
- Frontend pods should not directly access Database pod

### Usecase
Only application pods can connect to MySQL/PostgreSQL.

In Th Amazon EKS, Using AWS VPC CNI 
```bash
kubectl get daemonset aws-node -n kube-system
kubectl describe daemonset aws-node -n kube-system
ENABLE_NETWORK_POLICY=true
```
## Kubernetes network Policy
A network Policy is K8s resources that acts like pod level firewall
it controls
- Ingress
- Egress

```By Default any Pod can talk to any Pod and NetworkPolicy changes this to Zero Trust Networking```


Without Network Policies
PodA --> PodB
PodB --> Database
PodA --> Internet


### Production Strategy 

####  step 1 Default Deny Everything which results to Nothing talks to anything
```bash
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
spec:
  podSelector: {}
  policyTypes:
  - Ingress
  - Egress
```

#### Step 2 Allow DNS
Without DNS pods cannot resolve
```bash
Pods cannot resolve:
amazonaws.com
google.com
internal services
```
### Allowing DNS to resolve
```bash
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns
spec:
  podSelector: {}
  policyTypes:
  - Egress

  egress:
  - to:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: kube-system

    ports:
    - protocol: UDP
      port: 53
    - protocol: TCP
      port: 53
```
Allow traffic to pods
inside the kube-system namespace


## Golden Rule for setting up rules

```bash
A mature production Kubernetes cluster should have:

✅ Default Deny Ingress
 ✅ Default Deny Egress
 ✅ DNS Exception
 ✅ Namespace Segmentation
 ✅ Application-Specific Policies
 ✅ Monitoring Visibility (Cilium Hubble/Calico)
 ✅ Periodic Policy Audits
```

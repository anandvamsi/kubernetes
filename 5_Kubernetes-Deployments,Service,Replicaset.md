# Kubectl commands:


## Deployment 
Deployments are a higher-level abstraction built on top of the Kubernetes Pods and ReplicaSets.
A Deployment is a management tool for controlling the behavior of pods. By default, Kubernetes runs one instance for each Pod you create. However, by defining a Deployment object, you can specify that Kubernetes should run multiple instances of the pod. 
Behind the scenes, the Deployment object creates ReplicaSets to run the required instances of the pod

```Creating and Updating Pods```: Deployments ensure that the specified number of pod replicas are running at all times. They can also be used to update pods to a new version by rolling out updates incrementally.

```Rollback```: If an update causes issues, Deployments can be rolled back to a previous version automatically or manually.

```Scaling```: Deployments support scaling the number of pod replicas up or down as needed.

```Self-healing```: Deployments can automatically replace failed or unresponsive pods to maintain the desired state.

Note: The Deployment object eliminates the need for administrators to manually run pods on Kubernetes nodes
if we remove the deployment this will eventually remove the respective replicaset and pods.

## Replicaset

A ReplicaSet is a Kubernetes object that runs multiple instances of a pod and ensures a certain number of pods is running at all times.
When a pod fails, the ReplicaSet immediately starts a new instance of the pod. 

At any given time, if the number of running instances does not match the specified number, it scales up and creates another instance of the pod with the same label. If there are extra pods, the ReplicaSet scales down by removing them.

By contrast, a Deployment is a higher-level concept that manages ReplicaSets and provides declarative updates to pods along with many other features. The Kubernetes documentation recommends that users do not directly work with ReplicaSets, instead using Deployments.

## TO create a nginx deployment
```bash
kubectl create deployment mongodel --image=mongo
```
## To view the deployment, replicaset, pods
```
kubectl  get deployments
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
mongod             1/1     1            1           19m
nginx-deployment   1/1     1            1           30m

kubectl  get replicaset
NAME                          DESIRED   CURRENT   READY   AGE
mongod-5c65944cb9             1         1         1       20m
nginx-deployment-6644f659f    1         1         1       25m
nginx-deployment-6d6565499c   0         0         0       30m


kubectl  get pods
NAME                               READY   STATUS    RESTARTS   AGE
mongod-5c65944cb9-9vhjt            1/1     Running   0          20m
nginx-deployment-6644f659f-b69dw   1/1     Running   0          25m
```

## Running the deployment with multiple replicas.
```
kubectl create deployment nginx2 --replicas=2 --image=nginx
```

## To edit the deployment
```
kubectl edit deployment <deployment-name>
>> the image version
```

## TO record the deployment 
```

kubectl create -f deployemnt-definition.yml --record


kubectl set image deployment/<deployment-name> <container-name>=nginx:<new-version>
kubectl rollout status  deployment/<deployment-name>

kubectl rollout history deployment/<deployment-name>
kubectl rollout undo deployment/<deployment-name>
This will update the existing deployment of the application by creating a new replicaset and pods
```

## To Rollback the deployments
```bash
kubectl rollout undo deployment my-deployment
```

## Verify the deployment status
```bash
kubectl get deployments
kubectl describe deployment my-deployment
```


## Debugging the pods
```code
kubectl get pod --watch
Kubect logs <podname>
kubectl describe pod <podname>
kubectl exec  -it <podname> -- bin/bash
```


# To change the image of the deployment
```bash
# method 1
kubectl set image deployment/<deployment-name> <container-name>=nginx:<new-version>---- Another way to set the image
kubectl set image deployment/frontend  simple-webapp=kodekloud/webapp-color:v2

method 2
kubectl set image deploy frontend simple-webapp=kodekloud/webapp-color:v1
Here simple-webapp is the name of the container
kodekloud/webapp-color:v1 is the new image with versio
```

## Service
Services enable communication between various components in a Kubernetes cluster, such as Pods, without requiring the clients to track IP addresses of individual Pods, which can change over time.

There are different types of :
```ClusterIP (default)```: Exposes the service on a cluster-internal IP. Only accessible within the cluster
- Reachable only within the cluster
- More secure
- Lower cost
- Standard production design

```NodePort```: Exposes the service on each Node’s IP at a static port. Accessible from outside the cluster using <NodeIP>:<NodePort>.
Mostly used for:
 - Testing
 - Lab environments
 - Some NGINX Ingress deployments

```LoadBalancer```: Creates an external load balancer (e.g., AWS ELB, Google Cloud Load Balancer) and assigns a fixed, external IP to the service.
```ExternalName```: Maps the service to the contents of the externalName field (e.g., a DNS name). No proxying of any kind is set up.
 
 
 A Kubernetes Service acts as entry point to running pods. You don’t need to worry about the exact number of running pods, ```how to distribute the load```, how to detect ready pods and so on. The Service will do all the work for yo

### service.yaml
```bash
apiVersion: v1
kind: Service
metadata:
  name: spring-boot-app-service
spec:
  selector:
    app: spring-boot-app
  ports:
    - port: 8080
      targetPort: 8080
```

## Expose.
Its possible to expose the application without creating service.yaml using Expose
```bash
kubectl expose deployment <Deployment name> \
  --type=NodePort \
  --port=80 \
  --target-port=80 \
  --name=nginx-service
```

### To view the endpoints 
```bash
kubectl get endpoints
Warning: v1 Endpoints is deprecated in v1.33+; use discovery.k8s.io/v1 EndpointSlice
NAME            ENDPOINTS                     AGE
kubernetes      10.244.149.237:6443           8m47s
nginx-service   172.17.0.5:80,172.17.0.6:80   18s
```

### To Test the webpage
```bash
curl http://172.17.0.5
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, nginx is successfully installed and working.
Further configuration is required for the web server, reverse proxy, 
API gateway, load balancer, content cache, or other features.</p>

<p>For online documentation and support please refer to
<a href="https://nginx.org/">nginx.org</a>.<br/>
To engage with the community please visit
<a href="https://community.nginx.org/">community.nginx.org</a>.<br/>
For enterprise grade support, professional services, additional 
security features and capabilities please refer to
<a href="https://f5.com/nginx">f5.com/nginx</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
```

## Using Cluster IP
To invoke the application using the  Cluster Ip
```bash
kubectl get service/nginx-service
NAME            TYPE       CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE
nginx-service   NodePort   172.20.119.130   <none>        80:32662/TCP   13m
```

```bash
curl http://172.20.119.130
```

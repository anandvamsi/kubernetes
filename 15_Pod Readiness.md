
# Pod Rediness.

Pod Readiness indicates whether a pod is ready to receive traffic from a Kubernetes Service.
In simple terms:
-
- ```Readiness = Can this pod accept and handle application requests?```
1. How does Pod Readiness work?
Kubernetes uses a Readiness Probe to check whether your application inside a container is ready to serve requests.

For example:
- Your application starts.
- It takes 30 seconds to initialize.
- During initialization, it cannot handle requests.
- Kubernetes keeps the pod out of the Service endpoints.
- Once the readiness probe succeeds, Kubernetes marks the pod as Ready

```bash
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
spec:
  containers:
    - name: nginx
      image: nginx:latest
      ports:
        - containerPort: 80

      readinessProbe:
        httpGet:
          path: /
          port: 80
        initialDelaySeconds: 5
        periodSeconds: 10
        timeoutSeconds: 2
        failureThreshold: 3

```
```
httpGet	Sends an HTTP request
path: /	Checks the root URL
port: 80	Checks port 80
initialDelaySeconds: 5	Waits 5 seconds before first check
periodSeconds: 10	Checks every 10 seconds
failureThreshold: 3	Three consecutive failures mark it not ready
```

What happens if a readiness probe fails three consecutive times?
Answer:
1. Kubernetes marks the pod as NotReady.
2. The pod is removed from the matching Service endpoints.
3. New traffic is no longer routed to that pod through the Service.
4. The container continues running.
5. Kubernetes keeps checking the readiness probe.
6. Once the probe succeeds, the pod becomes Ready and is added back to the Service endpoints.

# Kubernetes Ingress controller

A Kubernetes Ingress Controller is a component that listens for Kubernetes Ingress resources and automatically configures a load balancer, reverse proxy, 
or gateway to route external traffic to the correct services inside the cluster.

```bash
Internet User
      │
      ▼
Ingress Controller
      │
 ┌────┴────┐
 ▼         ▼
Frontend   API
Service    Service

1 ALB/NGINX
     │
 ┌────┼────┐
 ▼    ▼    ▼
 /    /api /admin

```

## Thump Rule
If you're using an Ingress Controller, then frontend and backend services should almost always be ```ClusterIP```. 
The Ingress Controller becomes the single external entry point, and all application services remain internal to the cluster


## Example of ingress
```bash
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: web-ingress
spec:
  rules:
  - host: app.company.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend-service
            port:
              number: 80
```

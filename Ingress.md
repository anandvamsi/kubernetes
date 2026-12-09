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
```bash
If you're using an Ingress Controller, then frontend and backend services should almost always be ```ClusterIP```. 
The Ingress Controller becomes the single external entry point, and all application services remain internal to the cluster

Use an Ingress Controller whenever you have multiple HTTP/HTTPS applications that should share a single entry point, SSL certificate, and load balancer.

Use a LoadBalancer Service directly when exposing a single service or a non-HTTP protocol such as PostgreSQL, Redis, Kafka, RabbitMQ, or MQTT.
```

## What does the ingress controller actually Do
- Watches Kubernetes Ingress resources.
- Creates an AWS ALB.
- Creates Target Groups.
- Creates Listener Rules.
- Registers pod endpoints.


## Usecase-1:: Example of ingress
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

## Usecase-2:: Multi Tenant SaaS Application
```bash
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: projecthub-ingress

spec:
  ingressClassName: alb

  rules:

  - host: contoso.projecthub.com-
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend-service
            port:
              number: 80

  - host: fabrikam.projecthub.com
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


# Deploy, Scale and Troubleshoot a Web Application on Kubernetes

## 1. Project Overview

This project demonstrates how to deploy, manage, scale and troubleshoot an Nginx web application using Kubernetes.

The application runs on a local Minikube cluster using Docker as the driver.

The project demonstrates:
- Deploying an Nginx application using a Kubernetes Deployment.
- Exposing the application through a ClusterIP Service.
- Scaling the application from one replica to two replicas.
- Testing internal Service communication.
- Introducing and diagnosing a Service selector fault.
- Restoring the Service and verifying application recovery.

## 2. Tools Used

- Kubernetes
- Minikube
- Docker
- kubectl
- Nginx
- YAML
- Ubuntu Linux

## 3. Project Structure


week13-kubernetes-lisa/
├── deployment.yaml
├── service.yaml
├── README.md
└── evidence/

```

## 4. Prerequisites

The following tools are required:

- Docker
- Minikube
- kubectl
- Visual Studio Code (optional)

## 5. Cluster Setup

Start Minikube using the Docker driver:

```bash
minikube start --driver=docker
```

Check the cluster status:

```bash
minikube status
```

Check the current Kubernetes context:

```bash
kubectl config current-context
```

Check the cluster node:

```bash
kubectl get nodes
```

Create the project namespace:

```bash
kubectl create namespace lw-week13
```

## 6. Application Configuration

The application uses the Nginx image:

`nginx:stable-alpine`

The Deployment is named `lw-web` and runs in the `lw-week13` namespace.

The initial configuration starts with one replica. It includes:

- An HTTP readiness probe checking the root path `/` on port 80.
- CPU request of 100m and CPU limit of 250m.
- Memory request of 64Mi and memory limit of 128Mi.

### Readiness Probe

The readiness probe checks whether Nginx is ready to receive traffic. Kubernetes uses this information to determine whether the Pod should receive Service traffic.

### Resource Requests

Requests specify the CPU and memory resources Kubernetes uses when scheduling the Pod.

### Resource Limits

Limits define the maximum CPU and memory resources the container is allowed to use.

## 7. Deploying the Application

Apply the Deployment and Service configurations:

```bash
kubectl apply -f deployment.yaml -f service.yaml
```

Check the Deployment rollout:

```bash
kubectl -n lw-week13 rollout status deployment/lw-web --timeout=120s
```

Inspect the resources:

```bash
kubectl -n lw-week13 get deployments,pods,services
```

Check Pod labels:

```bash
kubectl -n lw-week13 get pods --show-labels
```

Inspect EndpointSlices:

```bash
kubectl -n lw-week13 get endpointslices -l kubernetes.io/service-name=lw-web
```

## 8. Accessing the Application

The application was exposed locally using Kubernetes port-forwarding:

```bash
kubectl -n lw-week13 port-forward service/lw-web 8080:80
```

The application was accessed through:

`http://localhost:8080`

HTTP connectivity was verified using:

```bash
curl -I http://localhost:8080
```

The Nginx welcome page and successful HTTP response confirmed that the application was accessible.

## 9. Scaling the Application

The Deployment was initially configured with one replica.

It was scaled to two replicas using:

```bash
kubectl -n lw-week13 scale deployment/lw-web --replicas=2
```

The rollout was verified using:

```bash
kubectl -n lw-week13 rollout status deployment/lw-web --timeout=120s
```

The Pods were inspected using:

```bash
kubectl -n lw-week13 get pods -l app=lw-web -o wide
```

The final `deployment.yaml` was also updated to use:

```yaml
replicas: 2
```

This ensures that the saved configuration matches the running Deployment.

Both application Pods reached the Running and Ready state.

## 10. Testing Internal Service Communication

A temporary BusyBox client Pod was created:

```bash
kubectl -n lw-week13 run lw-client --image=busybox:1.37 --restart=Never --command -- sleep 3600
```

Wait for the client Pod to become ready:

```bash
kubectl -n lw-week13 wait --for=condition=Ready pod/lw-client --timeout=120s
```

Test communication with the Nginx Service:

```bash
kubectl -n lw-week13 exec lw-client -- wget -T 5 -qO- http://lw-web
```

The request successfully returned the Nginx HTML welcome page.

This confirmed that the Service could route internal cluster traffic to the application Pods.

## 11. Introducing and Troubleshooting a Fault

To demonstrate Kubernetes troubleshooting, a deliberate configuration error was introduced into the Service selector.

The original selector was:

```yaml
selector:
  app: lw-web
```

It was temporarily changed to:

```yaml
selector:
  app: wrong-label
```

The change was introduced using:

```bash
kubectl -n lw-week13 patch service lw-web --type=merge -p '{"spec":{"selector":{"app":"wrong-label"}}}'
```

The internal client request was repeated:

```bash
kubectl -n lw-week13 exec lw-client -- wget -T 5 -qO- http://lw-web
```

The request failed because the Service could no longer find matching application Pods.

### Diagnostic Commands

The following commands were used to investigate the issue:

```bash
kubectl -n lw-week13 get pods --show-labels
```

```bash
kubectl -n lw-week13 describe service lw-web
```

```bash
kubectl -n lw-week13 get endpointslices -l kubernetes.io/service-name=lw-web -o yaml
```

### Root Cause

The Service selector did not match the labels assigned to the Nginx Pods.

The application Pods retained the label `app: lw-web`, while the Service was searching for `app: wrong-label`.

As a result, the Service had no matching ready backends, even though the application Pods themselves remained healthy.

### Resolution

The Service selector was restored to:

```yaml
selector:
  app: lw-web
```

The corrected Service configuration was applied:

```bash
kubectl apply -f service.yaml
```

The EndpointSlices were checked again:

```bash
kubectl -n lw-week13 get endpointslices -l kubernetes.io/service-name=lw-web
```

The internal client request was repeated:

```bash
kubectl -n lw-week13 exec lw-client -- wget -T 5 -qO- http://lw-web
```

The Nginx HTML page was successfully returned again, confirming that Service communication had been restored.

The final Deployment was checked to confirm that both replicas remained ready.

## 12. Lessons Learned

During this exercise, I learned how Kubernetes Deployments manage application Pods, how Services use selectors to discover backends, and how readiness probes help control traffic routing.

I also learned how to scale an application, test internal cluster communication, diagnose Service connectivity problems using EndpointSlices and Pod labels, and restore a faulty configuration.

One challenge encountered was the time required to download the Nginx container image. The image was eventually pulled successfully, and the container started without restarting.

## 13. Cleanup

After saving all project evidence, the namespace can be deleted using:

```bash
kubectl delete namespace lw-week13
```

This removes the assignment resources created in the namespace.

## 14. Evidence

Screenshots and command outputs are stored in the `evidence/` directory.

Evidence should include:

1. Minikube cluster context and Ready node.
2. Initial one-replica Deployment.
3. Nginx welcome page and successful HTTP response.
4. Two ready replicas after scaling.
5. Successful internal Service request before introducing the fault.
6. Wrong Service selector and failed request.
7. Diagnostic output showing the selector mismatch and absence of ready backends.
8. Restored Service selector and successful internal request.
9. Final Deployment showing two ready replicas.

---

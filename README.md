# Kubernetes Practical Experiment

## Analyze Resource Allocation, Scheduling, and Load Balancing in a Three-Node Cluster

### 1. Aim

To analyze resource allocation, pod scheduling, and load balancing in a three-node Kubernetes cluster by deploying applications, configuring CPU and memory requests and limits, observing pod distribution, and studying Service load balancing.

### 2. Requirements

- Three-node Kubernetes cluster
- kubectl configured and connected to the cluster
- Internet connectivity to download container images
- PowerShell or terminal

### 3. Technologies Used

- Kubernetes
- Docker
- KIND
- NGINX
- YAML
- kubectl

### 4. Project Structure

```text
Kubernetes-Resource-Allocation/
│
├── deployment.yaml
├── service.yaml
├── README.md
│
└── screenshots/
    ├── 01-cluster-nodes.png
    ├── 02-node-metrics.png
    ├── 03-initial-deployment.png
    └── 04-load-balancing-test.png
```

### 5. Experiment Procedure

#### Step 1: Verify Kubernetes Cluster

```bash
kubectl get nodes -o wide
```

This command displays the nodes and their status in the Kubernetes cluster.

#### Step 2: Analyze Available Resources

```bash
kubectl top nodes
```

This command displays CPU and memory utilization across the cluster nodes.

#### Step 3: Create Deployment

Created `deployment.yaml` with the following configuration:

| Parameter | Value |
|---|---|
| Deployment name | resource-demo |
| Container image | nginx |
| Initial replicas | 6 |
| CPU request | 100m |
| CPU limit | 200m |
| Memory request | 64Mi |
| Memory limit | 128Mi |

```bash
kubectl apply -f deployment.yaml
```

#### Step 4: Analyze Pod Scheduling

```bash
kubectl get pods -o wide
kubectl get events --sort-by=.metadata.creationTimestamp
```

These commands help inspect pod placement and scheduling events.

#### Step 5: Analyze Resource Allocation

```bash
kubectl describe nodes
kubectl top pods
```

These commands display allocated resources and current pod utilization.

#### Step 6: Scale Deployment

The deployment can be scaled from six to twelve replicas using:

```bash
kubectl scale deployment resource-demo --replicas=12
kubectl get pods -o wide
```

#### Step 7: Create Kubernetes Service

Created `service.yaml` with the following configuration:

| Parameter | Value |
|---|---|
| Service name | nginx-service |
| Service type | NodePort |
| Service port | 80 |
| Target port | 80 |
| NodePort | 30080 |

```bash
kubectl apply -f service.yaml
```

#### Step 8: Verify Load-Balancing Endpoints

```bash
kubectl get services
kubectl get endpoints nginx-service
kubectl get endpointslices
```

These commands inspect the Service and its registered backend endpoints.

#### Step 9: Test the Application

```text
http://NODE-IP:30080
```

The application can be accessed using a reachable node IP address and the configured NodePort.

#### Step 10: Observe Resource Utilization

```bash
kubectl top nodes
kubectl top pods
```

These commands help compare resource utilization before and after scaling.

#### Step 11: Clean Up Resources

```bash
kubectl delete service nginx-service
kubectl delete deployment resource-demo
```

These commands remove the experiment resources.

### 6. Configuration Details

**Deployment Configuration**

| Configuration | Value |
|---|---|
| Deployment | resource-demo |
| Image | nginx |
| Initial replicas | 6 |
| Scaled replicas | 12 |
| CPU request | 100m |
| CPU limit | 200m |
| Memory request | 64Mi |
| Memory limit | 128Mi |

**Service Configuration**

| Configuration | Value |
|---|---|
| Service | nginx-service |
| Type | NodePort |
| Port | 80 |
| Target port | 80 |
| NodePort | 30080 |

### 7. Experiment Screenshots

The repository contains selected reference screenshots illustrating the experiment:

1. Three-node cluster verification
2. Node resource utilization
3. Initial deployment
4. Load-balancing test

These images are reference material from the source experiment and are not independent execution evidence.

### 8. Observations

- Examined the structure of a three-node Kubernetes cluster.
- Studied CPU and memory resource utilization.
- Reviewed an NGINX Deployment configured with six replicas.
- Studied pod scheduling and resource allocation.
- Reviewed deployment scaling and NodePort Service configuration.
- Examined the load-balancing test reference output.

### 9. Expected Learning Outcomes

- Understand Kubernetes CPU and memory resource allocation.
- Understand resource requests and limits.
- Learn how the Kubernetes scheduler assigns pods to nodes.
- Understand how scaling affects pod distribution.
- Learn how Kubernetes Services expose applications.
- Understand node and pod resource monitoring.

### 10. Result

The experiment demonstrates Kubernetes resource allocation, pod scheduling, deployment scaling, and Service-based load balancing concepts in a three-node cluster.

### 11. Conclusion

This experiment provides an understanding of Kubernetes resource management, pod scheduling, deployment scaling, and Service-based load balancing in a multi-node cluster.


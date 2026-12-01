# Task 1: Study Kubernetes Architecture and Deploy a Sample Pod

## 1. Objective

The objective of this task is to understand Kubernetes architecture, identify the responsibilities of Control Plane and Worker Node components, and manually deploy a sample NGINX Pod using a Kubernetes YAML configuration file.

## 2. Kubernetes Architecture

Kubernetes is an open-source container orchestration platform used to automate the deployment, scaling, and management of containerized applications.

A Kubernetes cluster consists of two major parts:

- Control Plane
- Worker Nodes

### 2.1 Control Plane Components

The Control Plane manages the Kubernetes cluster and maintains its desired state.

**1. API Server (kube-apiserver)**
- Acts as the entry point to the Kubernetes cluster.
- Handles requests from kubectl and other Kubernetes components.
- Validates and processes API requests.

**2. etcd**
- A distributed key-value database.
- Stores cluster configuration and state information.
- Acts as the source of truth for Kubernetes.

**3. Scheduler (kube-scheduler)**
- Assigns newly created Pods to suitable Worker Nodes.
- Considers CPU, memory, resource requirements, and scheduling constraints.

**4. Controller Manager (kube-controller-manager)**
- Runs controllers that monitor the cluster.
- Ensures the actual state matches the desired state.
- For example, it helps maintain the required number of Pods.

**5. Cloud Controller Manager**
- Integrates Kubernetes with cloud providers such as AWS, Azure, and Google Cloud.
- Manages cloud-specific resources such as load balancers and networking.

### 2.2 Worker Node Components

Worker Nodes run the actual application workloads.

**1. Kubelet**
- An agent running on every Worker Node.
- Communicates with the API Server.
- Ensures assigned Pods and their containers are running properly.

**2. Kube Proxy**
- Maintains network rules for Kubernetes Services.
- Helps route traffic to the appropriate Pods.

**3. Container Runtime**
- Responsible for running containers.
- Kubernetes communicates with the runtime through the Container Runtime Interface (CRI).
- Examples include containerd and CRI-O.

## 3. Kubernetes Architecture Workflow

When a user deploys an application:

1. The user creates a Kubernetes YAML file.
2. The user executes `kubectl apply -f pod.yaml`.
3. The request reaches the API Server.
4. The API Server validates the request and stores the cluster state in etcd.
5. The Scheduler selects a suitable Worker Node.
6. The Kubelet on that node receives the Pod assignment.
7. The Kubelet communicates with the Container Runtime to start the container.
8. Kube Proxy manages Service networking.
9. Kubernetes controllers continuously monitor the cluster state.

## 4. Deploy a Sample NGINX Pod

For this task, an NGINX container is deployed inside a Kubernetes Pod.

### Step 1: Create the YAML File

Create a file named `pod.yaml`.

```bash
vim pod.yaml
```

Add the following configuration:

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: nginx-pod
  labels:
    app: nginx

spec:
  containers:
    - name: nginx-container
      image: nginx:latest
      ports:
        - containerPort: 80
```

### Step 2: Explanation of YAML Configuration

**apiVersion**

```yaml
apiVersion: v1
```
Specifies the Kubernetes API version. Pods use the `v1` API version.

**kind**

```yaml
kind: Pod
```
Defines the Kubernetes resource type. In this case, we are creating a Pod.

**metadata**

```yaml
metadata:
  name: nginx-pod
  labels:
    app: nginx
```

Contains information about the Pod.

- `name`: Defines the Pod name.
- `labels`: Assigns labels used to identify and organize Kubernetes resources.

**spec**

```yaml
spec:
  containers:
```

Defines the desired configuration of the Pod, including the containers that should run inside it.

**container name**

```yaml
- name: nginx-container
```
Defines the name of the container.

**image**

```yaml
image: nginx:latest
```
Specifies the NGINX container image that Kubernetes will use.

**containerPort**

```yaml
ports:
  - containerPort: 80
```
Specifies the port on which the NGINX container listens.

Note: `containerPort` does not automatically expose the application outside the Pod.

## 5. Deploy the Pod

Apply the YAML configuration:

```bash
kubectl apply -f pod.yaml
```

Expected output:

```text
pod/nginx-pod created
```

## 6. Verify Pod Deployment

**Check Pod status:**

```bash
kubectl get pods
```

Expected output:

```text
NAME        READY   STATUS    RESTARTS   AGE
nginx-pod   1/1     Running   0          30s
```

**Get detailed Pod information:**

```bash
kubectl describe pod nginx-pod
```

This command displays Pod details, node assignment, container information, events, and status.

**Check container logs:**

```bash
kubectl logs nginx-pod
```

**Test NGINX using port forwarding:**

```bash
kubectl port-forward pod/nginx-pod 8080:80
```

Open another terminal and execute:

```bash
curl http://localhost:8080
```

If the deployment is successful, the NGINX welcome page HTML should be returned.

## 7. Delete the Pod

After completing the testing, delete the Pod:

```bash
kubectl delete -f pod.yaml
```

Expected output:

```text
pod "nginx-pod" deleted
```

## 8. Conclusion

In this task, I studied Kubernetes architecture and understood the responsibilities of Control Plane and Worker Node components.

I created a Kubernetes Pod configuration using YAML and manually deployed an NGINX container using `kubectl apply`.

I verified the deployment using `kubectl get pods`, inspected Pod details using `kubectl describe`, and tested the application using port forwarding.

This exercise helped me understand how Kubernetes schedules Pods, manages containers, and maintains the desired state of a cluster.

---

# Kubernetes Interview Questions and Answers

## 1. How do Kubernetes Control Plane Components Work Together? What Is the Role of etcd?

### Answer

The Kubernetes Control Plane manages the cluster through multiple components.

- **API Server (kube-apiserver):** Acts as the entry point and handles all API requests.
- **etcd:** Stores the cluster's configuration and state information.
- **Scheduler (kube-scheduler):** Assigns newly created Pods to suitable Worker Nodes based on available resources.
- **Controller Manager (kube-controller-manager):** Continuously monitors the cluster and ensures that the actual state matches the desired state.
- **Cloud Controller Manager:** Integrates Kubernetes with cloud providers such as AWS, Azure, and GCP.

All these components work together to maintain the desired state of the Kubernetes cluster.

### Role of etcd

etcd is particularly important because it acts as the source of truth for Kubernetes.

- It is a distributed key-value database.
- It stores Kubernetes cluster information.
- It maintains configuration and state information.
- It stores details about Pods, Nodes, Deployments, Services, ConfigMaps, and Secrets.

**In simple terms:** etcd works like the database of Kubernetes. It stores important cluster information that the Control Plane uses to manage the cluster.

---

## 2. If a Pod Fails to Start, What Steps Would You Take to Diagnose the Issue?

### Answer

If a Pod fails to start, I follow a systematic troubleshooting approach.

**Step 1: Check Pod Status**

First, I execute:

```bash
kubectl get pods
```

This command helps identify the current status of Pods.

**Step 2: Describe the Pod**

Next, I execute:

```bash
kubectl describe pod <pod-name>
```

This helps inspect Pod events and identify scheduling, image-pulling, or configuration issues.

**Step 3: Check Container Logs**

If the container has started and then crashed, I check its logs:

```bash
kubectl logs <pod-name>
```

If it has restarted, I also check the previous container logs:

```bash
kubectl logs <pod-name> --previous
```

**Step 4: Verify Configuration**

I verify the following:

- Container image and image tag.
- Environment variables.
- ConfigMaps and Secrets.
- Volume mounts.
- PersistentVolumeClaims.

**Step 5: Check Worker Node Resources**

If the Pod is stuck in Pending status, I check:

```bash
kubectl get nodes
kubectl describe node <node-name>
```

I investigate available CPU, memory, scheduling constraints, and PersistentVolumeClaims.

**Step 6: Fix and Redeploy**

After identifying the root cause, I fix the configuration and redeploy the Pod.

```bash
kubectl apply -f pod.yaml
```

Finally, I verify the Pod status:

```bash
kubectl get pods
```

---

## 3. Common Kubernetes Pod Statuses

| Status | Meaning |
|---|---|
| Pending | Pod has not been scheduled or is waiting for required resources. |
| ContainerCreating | Container is being prepared. |
| ImagePullBackOff | Kubernetes cannot pull the container image. |
| CrashLoopBackOff | Container repeatedly crashes and restarts. |
| ErrImagePull | Image download failed. |
| Running | Pod is running. |
| CreateContainerConfigError | Container configuration problem. |

---

## 4. Important Pod Troubleshooting Scenarios

| Scenario | First Thing to Investigate |
|---|---|
| Pod stuck in Pending | Node resources, scheduler events, PVCs. |
| ImagePullBackOff | Image name, tag, registry credentials. |
| CrashLoopBackOff | Application logs and container exit reason. |

---

## 5. Important Troubleshooting Commands

| Command | Purpose |
|---|---|
| `kubectl get pods` | Check Pod status. |
| `kubectl describe pod <pod-name>` | Inspect Pod details and events. |
| `kubectl logs <pod-name>` | Check container logs. |
| `kubectl logs <pod-name> --previous` | Check logs from the previous container instance. |
| `kubectl get nodes` | Check Worker Node status. |
| `kubectl describe node <node-name>` | Inspect Node resources and conditions. |
| `kubectl get events` | Check Kubernetes cluster events. |
| `kubectl apply -f pod.yaml` | Apply updated configuration. |

---



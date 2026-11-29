# Task: Study Kubernetes Architecture and Deploy a Sample Pod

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
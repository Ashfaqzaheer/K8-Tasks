# Task 1 — Control Plane Observation & Scheduling Flow

## 🎯 Goal

The goal of this task is to understand how Kubernetes control plane components interact when a Pod is created. We will create a simple Pod using the image `nginx:1.25` and observe how the request moves through the Kubernetes control plane until the Pod reaches the Running state.

---

## 📦 Image Used

nginx:1.25

---

## 📄 Pod Definition (pod.yaml)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
spec:
  containers:
    - name: nginx
      image: nginx:1.25
      ports:
        - containerPort: 80
🚀 Creating the Pod
The Pod is created using the following command:

kubectl apply -f pod.yaml
When this command is executed, kubectl sends a request to the Kubernetes API Server. The API Server is the main entry point to the cluster and handles all communication.

🔁 Complete Flow of Pod Creation
Below is the full lifecycle from request to running Pod.

1️⃣ Request Sent to kube-apiserver
When kubectl apply is executed:

The request is sent to the kube-apiserver.

The API Server validates the YAML.

Authentication and authorization checks are performed.

If valid, the Pod object is created.

At this stage, the Pod is created but not yet scheduled to any node.

2️⃣ kube-apiserver Stores Data in etcd
After validation:

The API Server stores the Pod object inside etcd.

etcd is the distributed key-value database that stores the entire cluster state.

etcd acts as Kubernetes' source of truth.

Important:
Only the kube-apiserver communicates directly with etcd.
Other components never access etcd directly.

3️⃣ kube-scheduler Detects Unscheduled Pod
The kube-scheduler continuously watches the API Server for Pods that do not have a node assigned.

When it detects the new Pod:

It evaluates available worker nodes.

It checks CPU, memory, taints, tolerations, and constraints.

It selects the most suitable node.

After making a decision, it updates the Pod object via the API Server with the selected node name.

You can verify this using:

kubectl describe pod nginx-pod
In the Events section, you will see something like:

Successfully assigned default/nginx-pod to worker-node-1
This confirms the scheduler made the scheduling decision.

4️⃣ kubelet Starts the Container
Once the Pod is assigned to a node:

The kubelet running on that specific node detects the new assignment.

It pulls the image nginx:1.25.

It creates and starts the container.

It reports the status back to the API Server.

You can verify where the Pod is running:

kubectl get pods -o wide
The NODE column shows the selected worker node.

5️⃣ Pod Reaches Running State
After the container starts successfully:

The Pod status becomes Running.

The updated state is stored in etcd.

The cluster now reflects the desired state.

🔎 Inspecting Control Plane Components
To view control plane components, run:

kubectl get pods -n kube-system
You will see core components such as:

kube-apiserver

kube-scheduler

kube-controller-manager

etcd

These components work together to manage the cluster.
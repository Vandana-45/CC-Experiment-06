# Experiment 6: Edge vs. Cloud Deployment of Microservices on Kubernetes

**Course:** Cloud Computing  
**Experiment:** 06  
**Platform:** Kubernetes with Kind (Kubernetes in Docker)  
**Workload:** Two HTTP microservices deployed on separate worker nodes

---

## 1. Overview

This experiment demonstrates how Kubernetes can place workloads on selected worker nodes to represent **Edge** and **Cloud** environments.

A three-node Kind cluster is created with one control-plane node and two worker nodes. The first worker is labelled as an Edge node and the second worker is labelled as a Cloud node. Kubernetes Deployments use `nodeSelector` so that:

- `edge-deployment` runs only on a node labelled `node-type=edge`.
- `cloud-deployment` runs only on a node labelled `node-type=cloud`.

Each Deployment runs a lightweight HTTP echo container. A Kubernetes ClusterIP Service exposes each Deployment inside the cluster. An in-cluster curl client is then used to test access to both Services by their DNS names.

The final part removes the Edge label to demonstrate that a Pod with a required `nodeSelector` cannot be scheduled when no node matches the selector.

## 2. Objectives

1. Create a multi-node Kubernetes cluster using Kind.
2. Apply labels to worker nodes to identify Edge and Cloud roles.
3. Deploy two microservices using Kubernetes Deployment resources.
4. Use `nodeSelector` to control which worker node runs each microservice.
5. Expose the Deployments using ClusterIP Services.
6. Test service discovery and HTTP communication using Kubernetes DNS names.
7. Observe the scheduling behaviour when a required node label is removed.

## 3. Architecture

```text
                 Kind Kubernetes Cluster
             (1 control-plane + 2 workers)

       +-----------------------+
       |     Control Plane     |
       | API Server / Scheduler|
       +-----------------------+
                   |
          +--------+--------+
          |                 |
+-------------------+  +-------------------+
|    Edge Worker    |  |    Cloud Worker   |
| node-type=edge    |  | node-type=cloud   |
|                   |  |                   |
| edge-deployment   |  | cloud-deployment  |
| edge-service      |  | cloud-service     |
+-------------------+  +-------------------+
          ^                 ^
          |                 |
          +--------+--------+
                   |
             curl test Pod
        (accesses both Services
          through Kubernetes DNS)
```

**Important concepts**

- **Node label:** Metadata attached to a Kubernetes node.
- **nodeSelector:** A hard scheduling requirement that selects nodes with matching labels.
- **Deployment:** Maintains the required number of Pod replicas.
- **ClusterIP Service:** Provides a stable internal endpoint for a group of Pods.
- **CoreDNS:** Resolves Kubernetes Service names inside the cluster.

## 4. Requirements

- Windows with PowerShell (or another supported terminal)
- Docker Desktop running
- Kind installed and available in PATH
- kubectl installed and available in PATH
- Internet access for pulling container images, unless the images are already available locally

Check the tools:

```powershell
docker --version
kind version
kubectl version --client
```

## 5. Repository Structure

```text
CC-Experiment-06/
├── images/
│   ├── Screenshot 2026-11-25 002248.png
│   ├── Screenshot 2026-11-25 002310.png
│   ├── Screenshot 2026-11-25 002331.png
│   └── Screenshot 2026-11-25 002344.png
├── kind-config.yaml
├── microservices.yaml
├── Experiment_6_Edge_vs_Cloud_Deployment_Manual.pdf
└── README.md
```

## 6. Implementation

Run the following commands from the directory containing `kind-config.yaml` and `microservices.yaml`.

### Step 1: Create the Kind cluster

The `kind-config.yaml` file defines one control-plane node and two worker nodes.

```powershell
kind create cluster --name nupur-2909 --config kind-config.yaml
kubectl get nodes
```

The cluster name is used in the generated node names. If you choose a different cluster name, replace `nupur-2909` in the node-label commands below with your chosen name.

### Step 2: Label the worker nodes

Label the first worker as Edge and the second worker as Cloud:

```powershell
kubectl label node nupur-2909-worker node-type=edge
kubectl label node nupur-2909-worker2 node-type=cloud
```

Verify the labels:

```powershell
kubectl get nodes -L node-type
```

The expected label mapping is:

| Node | Label |
|---|---|
| `nupur-2909-worker` | `node-type=edge` |
| `nupur-2909-worker2` | `node-type=cloud` |
| Control-plane node | No Edge/Cloud label required |

### Step 3: Deploy the microservices

Apply the Kubernetes resources defined in `microservices.yaml`:

```powershell
kubectl apply -f microservices.yaml
```

The manifest creates:

| Resource | Purpose |
|---|---|
| `edge-deployment` | Runs the Edge HTTP echo Pod on a node labelled `node-type=edge` |
| `edge-service` | Exposes the Edge Pod internally on port 80 |
| `cloud-deployment` | Runs the Cloud HTTP echo Pod on a node labelled `node-type=cloud` |
| `cloud-service` | Exposes the Cloud Pod internally on port 80 |

### Step 4: Verify Pod placement and Services

```powershell
kubectl get deployments
kubectl get pods -o wide
kubectl get services
```

Check the **NODE** column in the Pod output. The Edge Pod should be assigned to the Edge-labelled worker, and the Cloud Pod should be assigned to the Cloud-labelled worker.

### Step 5: Test communication through Kubernetes Services

Run a temporary curl Pod inside the cluster:

```powershell
kubectl run curl-test --rm -it --image=curlimages/curl --restart=Never -- sh -c "curl -s http://edge-service; curl -s http://cloud-service"
```

The client accesses the Services using their DNS names. It does not need to know the individual Pod IP addresses.

The response text is configured in `microservices.yaml`. The command should return the response from each service if both Pods are Ready and the Services have endpoints.

### Step 6: Test the nodeSelector constraint

Remove the Edge label from the Edge worker:

```powershell
kubectl label node nupur-2909-worker node-type-
```

Delete the currently running Edge Pod so that its Deployment creates a replacement:

```powershell
kubectl delete pod -l app=edge-service
kubectl get pods -o wide
```

Inspect the scheduling events:

```powershell
kubectl describe pod -l app=edge-service
```

Because no worker has the required `node-type=edge` label, the replacement Edge Pod should remain **Pending**. The scheduler events should indicate that no available node satisfies the Pod's scheduling requirements.

### Step 7: Restore the Edge label

Restore the label on the original Edge worker:

```powershell
kubectl label node nupur-2909-worker node-type=edge
kubectl get pods -o wide
```

The Pending Edge Pod should become schedulable once a matching node is available. Confirm that it reaches the Running state.

### Step 8: Clean up

When the experiment is complete, delete the Kind cluster:

```powershell
kind delete cluster --name nupur-2909
```

## 7. Expected Observations

Use your own terminal output when recording the experiment results.

| Test | Expected observation |
|---|---|
| Node labels | One worker is labelled Edge and the other Cloud |
| Normal scheduling | Edge and Cloud Pods are placed on their matching workers |
| Service access | Both Services respond through their Kubernetes DNS names |
| Edge label removed | Replacement Edge Pod remains Pending because no node matches its selector |
| Edge label restored | Edge Pod can be scheduled again |

Pod names, Pod IP addresses, and event wording can differ between runs. Do not treat example values as fixed outputs.

## 8. Edge Computing vs. Cloud Computing

| Edge Computing | Cloud Computing |
|---|---|
| Processes data closer to where it is generated. | Processes data in centralized data centres. |
| Helps reduce network latency for time-sensitive tasks. | Offers scalable compute and storage resources. |
| Often operates with limited local resources. | Commonly supports larger-scale processing and analytics. |
| Example: local sensor monitoring. | Example: centralized historical data analysis. |

## 9. Conclusion

This experiment demonstrates how Kubernetes node labels and `nodeSelector` can control the placement of microservices on different worker nodes representing Edge and Cloud environments. ClusterIP Services and CoreDNS provide stable internal service names, allowing workloads to communicate without depending on Pod IP addresses. Removing the required Edge label demonstrates that `nodeSelector` is a strict scheduling constraint: a Pod remains Pending when no eligible node matches the selector.

## 10. Lab Manual and Screenshots

The lab manual is provided as `Experiment_6_Edge_vs_Cloud_Deployment_Manual.pdf`. The `images/` directory contains the experiment screenshot files. Refer to the manual for the prescribed lab procedure and use terminal output from your own execution when preparing a practical record or evaluation.

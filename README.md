# Experiment 6: Edge vs. Cloud Deployment of Microservices on Kubernetes

![Cloud Computing](https://img.shields.io/badge/Domain-Cloud%20Computing-blue)
![Kubernetes](https://img.shields.io/badge/Orchestration-Kubernetes-326CE5)
![Kind](https://img.shields.io/badge/Cluster-Kind-orange)
![Deployment](https://img.shields.io/badge/Placement-Edge%20%7C%20Cloud-purple)

## 1. Overview

This experiment demonstrates how Kubernetes can place microservices on different worker nodes to represent **Edge** and **Cloud** environments. A three-node Kubernetes cluster is created using Kind. The two worker nodes are labelled with different values, and Kubernetes `nodeSelector` rules are used to schedule each microservice on its matching node.

Two lightweight HTTP services are deployed using the `hashicorp/http-echo` container image:

- **Edge service:** scheduled on the worker labelled `node-type=edge`.
- **Cloud service:** scheduled on the worker labelled `node-type=cloud`.

Kubernetes ClusterIP Services and CoreDNS allow the workloads to be reached using service names, without needing to know individual Pod IP addresses.

## 2. Objectives

1. Create a multi-node Kubernetes cluster using Kind.
2. Label worker nodes to represent Edge and Cloud infrastructure.
3. Deploy microservices using Kubernetes Deployments.
4. Use `nodeSelector` to control Pod placement.
5. Verify the assigned nodes using `kubectl get pods -o wide`.
6. Test service discovery and communication using Kubernetes DNS.
7. Remove a required node label and observe the scheduling result.
8. Restore the label and verify that the pending workload can be scheduled again.

## 3. Architecture

```text
                 Kind Kubernetes Cluster
              (1 control-plane, 2 workers)

        +----------------+   +----------------+
        | Edge Worker    |   | Cloud Worker   |
        | node-type=edge |   | node-type=cloud|
        |                |   |                |
        | Edge Pod       |   | Cloud Pod      |
        +-------+--------+   +--------+-------+
                |                     |
          edge-service           cloud-service
                \                     /
                 \                   /
                  In-cluster client
                  using CoreDNS names
```

## 4. Requirements

- Docker Desktop running
- Kind
- kubectl
- Windows PowerShell (commands below use PowerShell syntax)

Check the tools:

```powershell
docker --version
kind version
kubectl version --client
```

## 5. Project Structure

```text
CC_LAB_EXPERIMENT_06-main/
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

## 6. Implementation and Execution

Run all commands from the project root directory, where the YAML files are located.

### Step 1: Create the Kind cluster

The configuration file creates one control-plane node and two worker nodes.

```powershell
kind create cluster --name cc-exp6 --config kind-config.yaml
kubectl get nodes
```

### Step 2: Label the worker nodes

Get the exact node names first:

```powershell
kubectl get nodes
```

For a cluster created with the name `cc-exp6`, label the two workers:

```powershell
kubectl label node cc-exp6-worker node-type=edge
kubectl label node cc-exp6-worker2 node-type=cloud
kubectl get nodes -L node-type
```

The expected label mapping is:

| Node | Label |
|---|---|
| `cc-exp6-worker` | `node-type=edge` |
| `cc-exp6-worker2` | `node-type=cloud` |

### Step 3: Deploy the microservices

```powershell
kubectl apply -f microservices.yaml
kubectl get deployments
kubectl get services
kubectl get pods -o wide
```

Check that the Edge Pod is assigned to the Edge worker and the Cloud Pod is assigned to the Cloud worker. Wait until both Pods are ready.

### Step 4: Test communication using Kubernetes DNS

Run a temporary curl Pod inside the cluster:

```powershell
kubectl run curl-test --rm -it --image=curlimages/curl --restart=Never -- sh -c "curl -s http://edge-service; echo; curl -s http://cloud-service; echo"
```

The responses should identify the Edge and Cloud services. The exact output should be recorded from the user's own execution.

### Step 5: Test the nodeSelector constraint

Remove the Edge label from the Edge worker:

```powershell
kubectl label node cc-exp6-worker node-type-
```

Delete the currently running Edge Pod so its Deployment creates a replacement:

```powershell
kubectl delete pod -l app=edge-service
kubectl get pods -o wide
kubectl describe pod -l app=edge-service
```

Because no worker node now matches `node-type=edge`, the replacement Edge Pod should remain Pending. Inspect the Events section of `kubectl describe` for the scheduler's actual `FailedScheduling` reason.

### Step 6: Restore the Edge label

```powershell
kubectl label node cc-exp6-worker node-type=edge
kubectl get pods -o wide
```

After the matching label is restored, the scheduler should be able to place the pending Edge Pod on the Edge worker.

### Step 7: Clean up

```powershell
kind delete cluster --name cc-exp6
``

## 7. Important Kubernetes Concepts

### Node labels

Labels are key-value pairs attached to Kubernetes objects. In this experiment, the labels distinguish the two worker-node roles:

- `node-type=edge`
- `node-type=cloud`

### nodeSelector

A `nodeSelector` is a hard scheduling constraint. A Pod can be scheduled only on a node whose labels match all the selector entries. If no available node matches, the Pod remains Pending.

### ClusterIP Service and CoreDNS

A ClusterIP Service provides a stable internal endpoint for a group of Pods. CoreDNS resolves the Service name (for example, `edge-service`) so that other Pods can access it without using a Pod IP address.

## 8. Edge vs. Cloud Comparison

| Edge Computing | Cloud Computing |
|---|---|
| Processing happens closer to data sources and users. | Processing happens in centralized data centres. |
| Useful for latency-sensitive and local workloads. | Useful for scalable compute, storage, and large-scale analytics. |
| May have limited compute and storage capacity. | Typically offers larger pools of compute and storage resources. |
| Example: local sensor event processing. | Example: centralized data analysis and storage. |

## 9. Screenshots

The `images/` folder is intended to document the main experiment stages:

1. Node labelling and verification.
2. Pod placement on the Edge and Cloud workers.
3. Communication with both services using DNS names.
4. Pending state after removing the Edge node label.

Use screenshots from the actual execution environment when documenting results. Do not treat example output or screenshots from another environment as results from a new run.

## 10. Conclusion

This experiment demonstrates that Kubernetes node labels and `nodeSelector` can control where microservices run in a cluster. It also shows that Kubernetes Services and CoreDNS provide stable service discovery across worker nodes. Removing a required label demonstrates that `nodeSelector` is a strict scheduling rule: a Pod cannot be placed on a node that does not satisfy its selector.

## Lab Manual

Refer to `Experiment_6_Edge_vs_Cloud_Deployment_Manual.pdf` for the accompanying experiment manual.

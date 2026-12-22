# Experiment 6 — Edge vs Cloud Deployment of Microservices on Kubernetes

![Cloud Computing](https://img.shields.io/badge/Domain-Cloud%20Computing-blue)
![Kubernetes](https://img.shields.io/badge/Orchestration-Kubernetes-326CE5)
![Kind](https://img.shields.io/badge/Cluster-Kind-orange)
![Scheduling](https://img.shields.io/badge/Scheduling-Node%20Labels%20%26%20nodeSelector-purple)

## 1. Introduction

This experiment demonstrates how Kubernetes can deploy workloads to different node groups representing Edge and Cloud environments. A local three-node cluster is created with Kind (Kubernetes in Docker): one control-plane node and two worker nodes.

The worker nodes are labelled to represent the two environments:

- Edge worker: `node-type=edge`
- Cloud worker: `node-type=cloud`

Two small HTTP microservices are deployed using the `hashicorp/http-echo` image. Kubernetes `nodeSelector` rules constrain each Deployment to its matching worker. ClusterIP Services and Kubernetes DNS provide stable names for accessing the microservices from inside the cluster.

## 2. Objectives

1. Create a three-node Kubernetes cluster using Kind.
2. Apply labels to distinguish Edge and Cloud worker nodes.
3. Deploy Edge and Cloud microservices using Kubernetes Deployments.
4. Use `nodeSelector` to control Pod placement.
5. Verify Pod placement by inspecting the assigned node.
6. Test access to both services through Kubernetes DNS.
7. Remove the Edge label and observe the scheduling constraint.
8. Restore the label and verify that the Edge Pod can be scheduled.

## 3. Architecture

```text
                  Kind Kubernetes Cluster
              (1 control plane, 2 workers)

       +--------------------+  +--------------------+
       | Edge worker        |  | Cloud worker       |
       | node-type=edge     |  | node-type=cloud    |
       |                    |  |                    |
       | Edge microservice  |  | Cloud microservice |
       +---------+----------+  +----------+---------+
                 |                        |
            edge-service             cloud-service
                 \                        /
                  \                      /
                   In-cluster client
                  (Kubernetes DNS)
```

## 4. Tools and Technologies

| Tool | Purpose |
|---|---|
| Docker Desktop | Runs Kind node containers |
| Kind | Creates the local Kubernetes cluster |
| kubectl | Manages Kubernetes resources |
| Kubernetes Deployments | Maintain the microservice Pods |
| Kubernetes Services | Provide stable internal endpoints |
| CoreDNS | Resolves Service names inside the cluster |
| hashicorp/http-echo | Provides simple HTTP responses |
| curlimages/curl | Tests service connectivity |

## 5. Repository Contents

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

## 6. Step-by-Step Execution

Run these commands in PowerShell from the directory containing the YAML files.

### Step 1 — Create the Kind cluster

The `kind-config.yaml` file defines one control-plane node and two worker nodes.

```powershell
kind create cluster --name cc-exp6 --config kind-config.yaml
kubectl get nodes
```

### Step 2 — Label the worker nodes

For a cluster named `cc-exp6`, Kind creates the worker nodes with the following names:

```powershell
kubectl label node cc-exp6-worker node-type=edge
kubectl label node cc-exp6-worker2 node-type=cloud
kubectl get nodes -L node-type
```

The output should show the Edge label on `cc-exp6-worker` and the Cloud label on `cc-exp6-worker2`. If your node names differ, use the exact names shown by `kubectl get nodes`.

### Step 3 — Deploy the microservices

```powershell
kubectl apply -f microservices.yaml
kubectl get deployments
kubectl get services
kubectl get pods -o wide
```

Wait until both Pods are Ready. The `NODE` column in `kubectl get pods -o wide` should show the Edge Pod on the Edge worker and the Cloud Pod on the Cloud worker.

### Step 4 — Test both services using Kubernetes DNS

Run a temporary client Pod inside the cluster:

```powershell
kubectl run curl-test --rm -it --image=curlimages/curl --restart=Never -- sh -c "curl -s http://edge-service; echo; curl -s http://cloud-service; echo"
```

The command sends an HTTP request to each ClusterIP Service by its DNS name. The responses should identify the Edge and Cloud microservices. Record the actual output from your own run.

### Step 5 — Test the scheduling constraint

Remove the Edge label from the Edge worker:

```powershell
kubectl label node cc-exp6-worker node-type-
```

Delete the existing Edge Pod so its Deployment creates a replacement:

```powershell
kubectl delete pod -l app=edge-service
kubectl get pods -o wide
kubectl describe pod -l app=edge-service
```

The replacement Pod should remain Pending while no worker node matches `node-type=edge`. Check the Events section of the describe output for the actual `FailedScheduling` message.

### Step 6 — Restore the Edge label

```powershell
kubectl label node cc-exp6-worker node-type=edge
kubectl get pods -o wide
```

After the label is restored, the scheduler can place the pending Edge Pod on the matching worker. Wait for it to become Ready.

### Step 7 — Delete the cluster

```powershell
kind delete cluster --name cc-exp6
```

## 7. Explanation of Key Concepts

### Node labels

A Kubernetes label is a key-value pair attached to an object. Here, labels identify the role of each worker node:

- `node-type=edge`
- `node-type=cloud`

### nodeSelector

The `nodeSelector` field is a hard scheduling requirement. Kubernetes schedules a Pod only on a node whose labels match the selector. If no node matches, the Pod remains Pending until a suitable node becomes available.

### Kubernetes Service and DNS

A ClusterIP Service provides a stable internal endpoint for a group of Pods. CoreDNS resolves the Service name, allowing workloads to communicate using names such as `http://edge-service` and `http://cloud-service` instead of relying on changing Pod IP addresses.

## 8. Edge Computing vs Cloud Computing

| Edge Computing | Cloud Computing |
|---|---|
| Processes data closer to where it is generated. | Processes data in centralized data centres. |
| Useful for latency-sensitive workloads. | Useful for large-scale compute, storage, and analytics. |
| Often operates with more limited resources. | Can provide large and elastic resource pools. |
| Example: local sensor monitoring. | Example: centralized historical data analysis. |

## 9. Screenshots and Evidence

The `images/` directory is intended to document the experiment stages:

1. Node labelling and verification.
2. Pod placement on the Edge and Cloud workers.
3. HTTP communication with both Services using DNS names.
4. Pending state after removing the Edge node label.

Use the screenshots and observations from the actual execution being submitted. Do not report example output as a result of a new run.

## 10. Conclusion

This experiment demonstrates how Kubernetes node labels and `nodeSelector` control microservice placement across Edge and Cloud worker nodes. It also demonstrates that ClusterIP Services and CoreDNS allow workloads to communicate using stable service names, regardless of which worker node hosts the Pods. Removing the required Edge label illustrates that `nodeSelector` is a strict scheduling constraint.

## Lab Manual

The accompanying manual is named `Experiment_6_Edge_vs_Cloud_Deployment_Manual.pdf`. Refer to it for the lab's prescribed procedure and write-up.

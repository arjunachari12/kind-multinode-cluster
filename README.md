# Kind Multi-Node Cluster Setup

## Prerequisites
- Docker installed and running
- kind installed
- kubectl installed

## Steps

### 1. Create the cluster
Run the following command:

```bash
kind create cluster --name multi-node-cluster --config kind-config.yaml
```

### 2. Verify cluster
```bash
kubectl get nodes
```

You should see 1 control-plane and 2 worker nodes.

### 3. Delete cluster (optional)
```bash
kind delete cluster --name multi-node-cluster
```

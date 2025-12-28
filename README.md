# Kind Cluster with MetalLB and Nginx Load Balancing

This project sets up a local 5-node Kubernetes cluster using [Kind](https://kind.sigs.k8s.io/) (Kubernetes in Docker), installs [MetalLB](https://metallb.universe.tf/) as a bare-metal LoadBalancer implementation, and deploys a sample Nginx application to demonstrate load balancing.

## Prerequisites

-   **Docker Desktop** (must be running)
-   **Kind** (`brew install kind`)
-   **Kubectl** (`brew install kubectl`)

## Project Structure

-   `kind-config.yaml`: Configuration for a 5-node Kind cluster (1 Control Plane, 4 Workers).
-   `nginx-deployment.yaml`: Deploys 3 replicas of Nginx. Customizes the `index.html` to display the Pod Name for verification.
-   `nginx-service.yaml`: Exposes the Nginx deployment as a `LoadBalancer` service.
-   `metallb-config.yaml`: Configures MetalLB with an IP Address Pool and L2 Advertisement.

## Setup Instructions

### 1. Create the Cluster

Create a 5-node cluster named `kind-5-node`:

```bash
kind create cluster --config kind-config.yaml --name kind-5-node
```

### 2. Install MetalLB

Apply the MetalLB manifest (native installation):

```bash
kubectl apply -f https://raw.githubusercontent.com/metallb/metallb/v0.13.7/config/manifests/metallb-native.yaml
```

Wait for the pods to be ready:

```bash
kubectl wait --namespace metallb-system \
                --for=condition=ready pod \
                --selector=app=metallb \
                --timeout=90s
```

Apply the MetalLB configuration (IP Pool: `172.18.255.200-250`):

```bash
kubectl apply -f metallb-config.yaml
```

### 3. Deploy Application

Deploy Nginx and the LoadBalancer Service:

```bash
kubectl apply -f nginx-deployment.yaml
kubectl apply -f nginx-service.yaml
```

## Verification

### Check Status

Ensure the external IP (`172.18.255.200`) is assigned:

```bash
kubectl get service nginx-service
```

### Testing Load Balancing

#### From Inside the Cluster (Reliable)
Since Docker Desktop on macOS/Windows isolates the container network, you cannot ping the LoadBalancer IP directly from your host without additional tools. The most reliable test is from *inside* a cluster node:

```bash
docker exec kind-5-node-control-plane bash -c "for i in {1..5}; do curl -s http://172.18.255.200 | grep 'Pod Name'; done"
```

You should see different pod names in the output, confirming that MetalLB is distributing traffic:
```
<p>Pod Name: nginx-deployment-75f59766bc-cngzn</p>
<p>Pod Name: nginx-deployment-75f59766bc-5njlz</p>
...
```

#### From macOS Host (Port Forwarding)
To access the app from your browser, use port forwarding. **Note:** `kubectl port-forward` does *not* load balance; it sticks to one pod per session.

```bash
kubectl port-forward service/nginx-service 8080:80
```
Access at [http://localhost:8080](http://localhost:8080).

#### From macOS Host (Direct Access)
To access the LoadBalancer IP `172.18.255.200` directly from your Mac, you need a helper tool to bridge the network:

1.  Install `docker-mac-net-connect`:
    ```bash
    brew install chipmk/tap/docker-mac-net-connect
    sudo brew services start chipmk/tap/docker-mac-net-connect
    ```
2.  Now you can `curl http://172.18.255.200` directly from your terminal.

## Teardown

To delete the cluster and all resources:

```bash
kind delete cluster --name kind-5-node
```

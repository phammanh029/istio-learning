# Overview

This contains the code for istio learning.


# Setup

Create cluster
```
k3d cluster create istio \
  --api-port 6550 \
  --agents 2 \
  -p "80:80@loadbalancer" \
  -p "443:443@loadbalancer"
```

## Install istio with helm

`helm repo add istio https://istio-release.storage.googleapis.com/charts`
`helm repo update`

Install base components: basic crds and namespace. (not include the gateway by default)
`helm install istio-base istio/base -n istio-system --create-namespace --wait`

Install istiod: control plane that manages and configures the proxy to route traffic to the mesh.
`helm install istiod istio/istiod --namespace istio-system --set profile=ambient --wait`

Install CNI node agents: This will detect pod as part of ambient mesh and redirect traffic accordingly.
`helm install istio-cni istio/cni -n istio-system --set profile=ambient --wait`

## Install data plane components

### zTunnel daemonset

This is the node proxy component of istio ambient mesh. It runs on each node and intercepts traffic to and from the pods on that node.
`helm install ztunnel istio/ztunnel -n istio-system --wait`

### Install gateway

(We need to remove `--wait` flag here because running it local won't have a LoadBalancer IP to wait for.)
`helm install istio-ingress istio/gateway -n istio-ingress --create-namespace`
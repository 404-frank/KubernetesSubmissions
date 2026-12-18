## Exercise 5.2

### steps taken:

- installed istio cli, a bit different on nixos
 added pkgs.istioctl to the configuration.nix followed by a build of Nix

 - 


### created the cluster and added istio to the cluster with:
```
k3d cluster create --api-port 6550 -p '9080:80@loadbalancer' -p '9443:443@loadbalancer' --agents 2 --k3s-arg '--disable=traefik@server:*'

followed by:
istioctl install --set profile=ambient --set values.global.platform=k3d
(due to timeouts on ztunnel creation, needed to restart the cluster)
```

### Gateway API:
```
kubectl get crd gateways.gateway.networking.k8s.io &> /dev/null || \
  kubectl apply --server-side -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.7.0/experimental-install.yaml


kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.32.1/samples/bookinfo/gateway-api/bookinfo-gateway.yaml


kubectl annotate gateway bookinfo-gateway networking.istio.io/service-type=ClusterIP --namespace=default

check status:
kubectl get gateway
```

### Prometheus:
```
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
kubectl create namespace monitoring
helm upgrade --install prom prometheus-community/prometheus \
  --namespace monitoring \
  --create-namespace \
  --values prometheus-values.yaml
```

### installed the sample app:
```
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.32.1/samples/bookinfo/platform/kube/bookinfo.yaml

kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.32.1/samples/bookinfo/platform/kube/bookinfo-versions.yaml
```

### port forward
kubectl port-forward svc/bookinfo-gateway-istio 8080:80

check with:
http://localhost:8080/productpage

### install kiali, the quick and simple version:
```
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.32/samples/addons/kiali.yaml
```




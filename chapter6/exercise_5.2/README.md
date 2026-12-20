## Exercise 5.2, steps taken

### Steps taken:

- Due to a move to anfresh os, installed a fresh cluster
- installed istio cli, a bit different on nixos:
- added pkgs.istioctl to the configuration.nix followed by a build of Nix
- (Left out the istion tree from the project in GitHub)



### Created the cluster
```
k3d cluster create --agents 2 -p 8081:80@loadbalancer --port 8082:30080@agent:0 --k3s-arg '--disable=traefik@server:0'
```

## Envoy gateway
```
kubectl apply --server-side -f https://github.com/envoyproxy/gateway/releases/latest/download/install.yaml
kubectl -n envoy-gateway-system rollout status deployment/envoy-gateway --timeout=180s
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

### k8smon en grafana
```
helm upgrade --install grafana grafana/grafana \
  --namespace monitoring \
  --values grafana-values.yaml

- get and note down the admin password:
kubectl get secret --namespace monitoring grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo

```

### Added Istio to the cluster with:
```
helm repo add istio https://blob.istio.io/istio-release/charts
helm repo update
kubectl create namespace istio-system
helm install istio-base istio/base -n istio-system --set defaultRevision=default --create-namespace
helm install istiod istio/istiod -n istio-system --set profile=ambient --wait
helm install istio-cni istio/cni -n istio-system --set profile=ambient --set global.platform=k3d --wait

To learn more about the release, try:
  $ helm status istio-cni -n istio-system
  $ helm get all istio-cni -n istio-system

helm install ztunnel istio/ztunnel -n istio-system --wait

```

### Gateway API
```
kubectl get crd gateways.gateway.networking.k8s.io &> /dev/null
kubectl apply --server-side -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.7.0/experimental-install.yaml
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.32.1/samples/bookinfo/gateway-api/bookinfo-gateway.yaml
kubectl annotate gateway bookinfo-gateway networking.istio.io/service-type=ClusterIP --namespace=default

check status:
kubectl get gateway
```


### installed the sample bookinfo app:
```
kubectl apply -f ./istio-1.32.2/samples/bookinfo/platform/kube/bookinfo.yaml
kubectl apply -f ./istio-1.32.2/samples/bookinfo/platform/kube/bookinfo-versions.yaml
```

### Add the default namespace to the mesh, and add add-ons:
```
kubectl label namespace default istio.io/dataplane-mode=ambient
kubectl label namespace monitoring istio.io/dataplane-mode=ambient
kubectl apply -f ./istio-1.32.2/samples/addons/prometheus.yaml
kubectl apply -f ./istio-1.32.2/samples/addons/kiali.yaml
```


### Different port forwards
```
Book info app:
kubectl port-forward svc/bookinfo-gateway-istio 8080:80
check with:
http://localhost:8080/productpage

Grafana:
kubectl port-forward --namespace monitoring svc/grafana 3000:80
Open with:
http://localhost:3000/
```

### Open the kiali dashboard
```
istioctl dashboard kiali
```

### Some testing
```
for i in $(seq 1 100); do curl -sSI -o /dev/null http://localhost:8080/productpage; done
```


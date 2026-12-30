## Exercise 5.3

Quite a hassle to get Istio up and running.
> Kept on running into an error when installing istio-cni:  
"failed to find plugin "istio-cni" in path [/var/lib/rancher/k3s/data/cni]".  

Finally found some extra arguments cniBinDir and cniConfDir which solved my issue, but needed several restarts of the cluster, didn't feel very solid.
***
 ## Result in Kiala:
 ![alt text](./screenshots/Screenshot_20261230_221746.png "Log output app in Kiala")

### What has been done:


### Build the greeter app, in dir greeter:
- docker build -t twodogwalker/greeter:0.1 .
- docker push twodogwalker/greeter:0.1
- build and push new log_outpout image

### Create the cluster

k3d cluster create --agents 2 -p 8081:80@loadbalancer --port 8082:30080@agent:0 --k3s-arg '--disable=traefik@server:0'


### CRD & gateway
kubectl get crd gateways.gateway.networking.k8s.io &> /dev/null
kubectl apply --server-side -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.7.0/experimental-install.yaml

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

### Postgres
- kubectl apply -f postgres/*
- create table according the sql notes.

### Log_output pv and pvc install
(just those two as they will not come up after the ztunnel is running)
- kubectl apply -f log_output/manifests/persistentvolume.yaml
- kubectl apply -f log_output/manifests/persistentvolumeclaim.yaml

### grafana
```
helm upgrade --install grafana grafana/grafana \
  --namespace monitoring \
  --values grafana-values.yaml

- get and note down the admin password:
kubectl get secret --namespace monitoring grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
```

### Istio
```
kubectl create namespace istio-system
helm install istio-base istio/base -n istio-system --set defaultRevision=default --create-namespace
helm install istiod istio/istiod -n istio-system --set profile=ambient --wait
helm install istio-cni istio/cni -n istio-system --set profile=ambient --set global.platform=k3d --set values.cni.cniBinDir=/var/lib/rancher/k3s/data/current/bin/ --set values.cni.cniConfDir=/var/lib/rancher/k3s/agent/etc/cni/net.d --wait
helm install ztunnel istio/ztunnel -n istio-system --wait
kubectl apply -f ./istio-1.32.2/samples/addons/prometheus.yaml
kubectl apply -f ./istio-1.32.2/samples/addons/kiali.yaml
```

### Set ambient on namespace
```
kubectl label namespace exercises istio.io/dataplane-mode=ambient
```

### greeter
```
apply the yaml files in greeter/manfests/*
```

### log output & pingpong
```
apply these:

- log_output/manifests/configmap.yaml
- ping_pong/manifests/configmap.yaml
- log_output/manifests/gatewayclass.yaml
- log_output/manifests/gateway.yaml
- log_output/manifests/service.yaml
- ping_pong/manifests/service.yaml
- log_output/manifests/deployment.yaml
- ping_pong/manifests/route.yaml
- ping_pong/manifests/route-redirect.yaml
- log_output/manifests/route.yaml
```


### Open the kiali dashboard
```
istioctl dashboard kiali
```

### Some testing
```
for i in $(seq 1 10); do curl -sSI -o /dev/null http://172.18.0.3/log; echo ${i}; sleep 2;  done
```

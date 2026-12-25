build greeter, in dir greeter:

docker build -t twodogwalker/greeter:0.1 .
docker push twodogwalker/greeter:0.1

build and push new log_outpout image

apply root kustomization.yaml

appl greeter/manfests/*

in 5.2 folder:
kubectl create namespace istio-system
helm install istio-base istio/base -n istio-system --set defaultRevision=default --create-namespace
helm install istiod istio/istiod -n istio-system --set profile=ambient --wait
helm install istio-cni istio/cni -n istio-system --set profile=ambient --set global.platform=k3d --wait
helm install ztunnel istio/ztunnel -n istio-system --wait

kubectl label namespace exercises istio.io/dataplane-mode=ambient
kubectl apply -f ./istio-1.32.2/samples/addons/prometheus.yaml
kubectl apply -f ./istio-1.32.2/samples/addons/kiali.yaml

### Open the kiali dashboard
```
istioctl dashboard kiali
```

### Some testing
```
for i in $(seq 1 10); do curl -sSI -o /dev/null http://172.18.0.2/log; done
```

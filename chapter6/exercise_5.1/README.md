## Exercise 5.1, a custom resource definition, and a controller

### build and load the image into the cluster:
```
docker build -t my_dummysite:0.5 .
k3d image import my_dummysite:0.5
```

## load the CRD and necessary yaml's:
```
cd cluster
kubectl apply -k .
```

## now test with a sample:
```
cd ..
kubectl apply -f ./sample_resource.yaml 
forward a port:
kubectl port-forward svc/dummysite-example 8080:80
```

## and test in a browser:
```
http://localhost:8080
```

## cleanup again:
```
kubectl delete -f ./sample_resource.yaml
cd cluster
kubectl delete -k .
```
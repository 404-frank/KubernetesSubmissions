## Exercise 5.4
Nice to play around with init and sidecar containers. I created a new fresh container for this again.

***
## Result in a browser:
 ![alt text](./screenshots/Screenshot_20270101_203925.png "random wiki page")

## After several mninutes its updated:
 ![alt text](./screenshots/Screenshot_20270101_204150.png "random wiki page")

### What has been done:
I created a clean cluster again, and tried to use only default images of nginx and curl, and configure the rest in the deployment.
Some hassle to get the commands correct, and almost fallback to a custom curl image with some python or so to create more grip and the scripting.
But fortunately I got the commands right after some experimenting.

So, what's left is a simple rollout:

### Create the cluster
```
k3d cluster create --agents 2 -p 8081:80@loadbalancer --port 8082:30080@agent:0 --k3s-arg '--disable=traefik@server:0'
```

### Deployed the wiki app
```
kubectl apply -f ./manifests/
```
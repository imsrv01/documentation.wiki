**Minukube version**

$ minikube version

minikube version: v0.28.2

**Start minukube**

$ minikube start 

**Kubectl **- 

command line utility to manage kubernetes cluster and applications

**get cluster details and health status**

$ kubectl cluster-info

Kubernetes master is running at https://172.17.0.22:8443

$ kubectl get nodes - 

Applications will be hosted on nodes, ready to accept applications for deployment
NAME       STATUS    ROLES     AGE       VERSION
minikube   Ready     <none>    7m        v1.10.0


**Deploy containers**

$ kubectl run first-deployment --image=katacoda/docker-http-server --port=80
deployment.apps/first-deployment created

$ kubectl get pods

NAME                                READY     STATUS    RESTARTS   AGE
first-deployment-59f6bb4956-wtkf8   1/1       Running   0          24s

$ kubectl expose deployment first-deployment --port=80 --type=NodePort
service/first-deployment exposed

$ export PORT=$(kubectl get svc first-deployment -o go-template='{{range.spec.ports}}{{if .nodePort}}{{.nodePort}}{{"\n"}}{{end}}{{end}}')

$ echo "Accessing host01:$PORT"
Accessing host01:31770
$ curl host01:$PORT
<h1>This request was processed by host: first-deployment-59f6bb4956-wtkf8</h1>

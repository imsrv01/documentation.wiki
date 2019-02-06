# Cluster information
$kubectl cluster-info

$kubectl get nodes

$kubectl describe nodes

# minikube
$minikube ip

# Namespaces
$kubectl get namespaces

$kubectl api-resources --namespaced=true

$kubectl api-resources --namespaced=false

# Deployments
$kubectl scale deployment rsvp --replicas=3

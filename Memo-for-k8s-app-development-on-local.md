# kubernetes-node-sample

## start minikube

```sh
minikube start --vm-driver=virtualbox
```

## confirm context

- ```kubectl cluster-info```
  - show cluster information
- ```kubectl config get-contexts```
  - show all context information
- ```kubectl config current-context```
  - show current context information

## switch context

```kubectl config use-context {context-name}```  

## set context

- ```kubectl config set-context --current --namespace={namespace-name}```
  - save the default namespace used subsequent kubectl commands to current context

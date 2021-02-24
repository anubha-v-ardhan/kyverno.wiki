## Install Helm
Helm Operator uses Tiller inside cluster to update deployments. In order to use Tiller, we must have Helm of version 2 installed.  
1. Proceed to [releases](https://github.com/helm/helm/releases).
2. Find last stable version 2 release of Helm and download it for your system.
3. Navigate to directory with downloaded Helm release.
4. Execute  
```
$ tar -xzvf helm-v2.xx.xx-linux-amd64.tar.gz # Be sure that you to specified correct version
$ sudo mv linux-amd64/helm /usr/local/bin/helm
```

## Install Tiller
Documentation says that Tiller installations is pretty simple:
```
$ helm init
```
But it no longer works since helm has changed default chart repository.  
So the solution is also simple - we will just specify new stable repo:
```
$ helm init --stable-repo-url https://charts.helm.sh/stable
```
In case if also doesn't work, see [this post](https://helm.sh/blog/new-location-stable-incubator-charts/) to verify stable repo link.  
Give Tiller cluster-admin role:
```
$ kubectl create -n kube-system serviceaccount tiller
$ kubectl --namespace kube-system create clusterrolebinding tiller-cluster-admin --clusterrole=cluster-admin --serviceaccount=kube-system:tiller
```
After this check if tiller deployment has `serviceAccount` and `serviceAccountName`:
```
$ kubectl get deploy tiller-deploy -n kube-system -o yaml | grep serviceAccount
```

If there is no such fields, patch the deployment:
```
$ kubectl --namespace kube-system patch deploy tiller-deploy -p '{"spec":{"template":{"spec":{"serviceAccount":"tiller"}}}}'
```

## Install Helm Operator
```
$ kubectl apply -f https://raw.githubusercontent.com/fluxcd/helm-operator/1.2.0/deploy/crds.yaml
$ helm repo add fluxcd https://charts.fluxcd.io
$ helm install --wait --name helm-operator --namespace fluxcd fluxcd/helm-operator
```

## Check Helm Operator work
Create HelmRelease resource:
```
cat <<-EOF | kubectl apply -f -
apiVersion: helm.fluxcd.io/v1
kind: HelmRelease
metadata:
  name: azure-arc-sample
  namespace: default
spec:
  releaseName: arc-k8s-demo
  chart:
    git: https://github.com/Azure/arc-helm-demo
    ref: master
    path: charts/azure-arc-sample
  values:
    serviceName: arc-k8s-demo
EOF
```

Check that pod is successfully created

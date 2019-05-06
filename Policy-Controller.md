### About 
Policy Controller is an implementation of Kubernetes core feature - [Resource controller](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/#custom-controllers). In our case, we use controller to monitor create/update/delete operations for [Policy](https://github.com/nirmata/kube-policy/wiki/Policies-for-Kubernetes-resources) resource.

When CRUD operations occur on Policy resource, controller calls corresponding callback (for example: OnCreate, OnDelete, etc.), and we can react on this event by executing logic in this callbacks.

Controller is a part of `kube-policy` executable, so it runs inside of cluster.

### GoLang types
Controller need Policy type to work with. Also Kubernetes has `client-go` library where you can find a [code generator](https://github.com/kubernetes/code-generator). It allows to generate some help types such as client (Kubernetes client compatible with Policy type), lister (responsible for caching and listing Policy types) and informer (polls cluster for Policy resources changes).
Generated Kubernetes client knows how to get Policy resources from cluster and marshal them to our GoLang Policy data type, so we can use controller to get this resources.

### Controller purpose
In `kube-policy` project Policy controller is used for getting policies from cluster (should be decomposed in future) and for running [Violation Monitor](https://github.com/nirmata/kube-policy/wiki/Policy-Violation#policy-violation-monitor) when policy is created.
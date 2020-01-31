**The decision whether to generate rule on pod controllers (in mutation webhook):**
Based on the annotation `policies.kyverno.io/podcontroller.generate` of a cluster policy:
- If it is empty, Kyverno sets the default value to `all` and generate an additional rule on all pod controllers: DaemonSet,Deployment,Job,StatefulSet
- If the user set to all, check the fields `name` and `labelSelector` in the resource description,
  - if any of them exists, skip generating the rule on pod controllers as the filter may not be applicable
  - if both not exist, generate an additional rule on all pod controllers
- If it's set by user, generate on the given pod controllers 

**Process the rules (in policy engine):**
Take the Deployment -> ReplicaSet -> Pod as an example:
- First comes in a CREATION request for Deployment, engine applies the rule on deployment:
  - On success: mutate the `podTemplate` with annotation`kyverno.io/policyapplied=true`
  - On failure: report the violation if **audit**, mutate the `podTemplate` with annotation`kyverno.io/policyapplied=true` (if **enforce**, the resource creation will be blocked, so there is no need to annotate `podTemplate`)
- Then comes in the CREATION request for Replicaset, skips it
- Last receives a Pod CREATION request, if the pod has the annotation `kyverno.io/policyapplied=true`, which indicates the policy already been processed on the pod controller, skips applying the rule on pod. If no such annotation, which means the pod is created in standalone mode, then applies the rule to it.

Several points to note:
1. We explicitly annotate the pod with `kyverno.io/policyapplied=true`, to mark that the rule has been already applied to the owner of this pod. Whenever we see this annotation, we'll skip processing the rule so the violation on pod would be suppressed.
2. ReplicaSet is excluded from the pod controller list unless there is a specific use case for it, as it introduces the extra complexity to the processing and reporting components and adds no value. Kubernetes also recommends [using Deployment instead](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/#when-to-use-a-replicaset).

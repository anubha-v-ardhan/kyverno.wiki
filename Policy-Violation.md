### Policy Violation
Policy Violations are generated when existing resources do not comply with a policy. Whenever there is an event(create/update/remove) for policy, we will process this policy against the matched existing resources. If there is any change (returned JsonPatch is not empty), we will add a violation to policy to indicate that.

The scenario when violation occures:
1. There is some resource on the cluster
2. New policy is created and it has either mutation or validation block
3. Violation Monitor gets from cluster a set of resources matching policy rule
4. Violation will be created with the following case:
   - If resource violates the mutation rule
   - If resource does not pass validation

### [Events](https://github.com/nirmata/kube-policy/wiki/Events)
Events are created only when violation occurs (only for existing resources when new policy is created or existing resource is updated)
Events are must be displayed in both policy and resource. User can watch events using:
```bash
kubectl describe policy some-policy
kubectl describe pod some-pod
```
Output will contain the same event text. That can be achieved by creating separate events for resource and policy OR by referencing same event in policy and resource.

Event must be deleted if violation is no longer actutal:
1. If resource is deleted
2. If resource is updated to valid state (violation re-check runs in Validating Webhook on resource update, if it has violations)

### Policy Violation Monitor
Policy Controller has a callback-functions that is subscribed for Policy resource creation/update/deletion. When policy is created, creation callback is called. If the policy has validation block, we will run Policy Violation Monitor inside this callback.

Monitor will analyze information about target resource from policy and then it will build a filter for  kubeClient instance to get resource list. The best way is to use kubeClient.RESTClient to get resource using filter.

After resource list getting is done, we can iterate through this list and check policy violation for each one.
If resource violates the policy, the Event resource will be created on cluster and written to this resource Events. Logs of the policy will be appended with violation details.

You can read how to create event and broadcast it somewhere in [this article](https://kubernetes.io/blog/2018/01/reporting-errors-using-kubernetes-events/).

Also code in [this comment](https://github.com/nirmata/kube-policy/issues/14#issuecomment-484891534) demonstrates example of creating event and broadcasting it to target resource body.

Next sequence diagram demonstrates Policy Violation Monitor work:


![img](https://github.com/nirmata/kube-policy/blob/NK-67_Validation_Patterns_Implementation/doc/PolicyViolationMonitor.png?raw=true)

Diagram is written using [QSDE](http://sdedit.sourceforge.net/)

Source:
```cpp
controller:ValidatingPolicyController
/resourceMonitor:ResourceMonitor
/kubeClient:Clientset
/resourceInformer:SharedInformerFactory
kubernetes:go-client
record:go-client
/recorder:record.EventRecorder[x]
  
controller:resourceMonitor=resourceMonitor.new(cfg, resync, controller)
resourceMonitor:kubeClient=kubernetes.NewForConfig(cfg)
kubernetes:kubeClient=kubeClient.new(cfg)
 
 
controller:>controller.onPolicyCreated()
 
controller:resourceMonitor.RunForPolicy(policy)
resourceMonitor:.KindToResource(policy.Spec.Kind) -> resource
resourceMonitor:RESTClient=kubeClient.RESTClient()
resourceMonitor:Request=kubeClient.Get()
resourceMonitor:Request=kubeClient.Resource(resource)
resourceMonitor:ResourceList=kubeClient.Do()
 
[c:for resource in ResourceList]
    [c:alt If PolicyFitsResource(policy, resource)]
        resourceMonitor:.return
    --[else]
        resourceMonitor:.// policy violation occured
        resourceMonitor:.// recorder stands for recorder and broadcaster (for simplicity)
        resourceMonitor:recorder=record.NewRecorder()
        record:recorder=recorder.new()
        resourceMonitor:.// create Event on cluster and write it to resource events
        resourceMonitor:recorder.Event(resource, EventTypeWarning, Reason, Message)
    [/c]
[/c]
```
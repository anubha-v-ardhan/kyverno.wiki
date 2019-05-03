### Policy Violation
The scenario when violation occures:
1. There is some resource on the cluster
2. New policy is created and it has validation block
3. Violation Monitor gets from cluster a set of resources matching policy rule.
4. If resource does not pass validation, new event is created inside resource body and log added to policy.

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
```
main:kube-policy
/resourceMonitor:ResourceMonitor
/kubeClient:Clientset
/resourceInformer:SharedInformerFactory
controller:PolicyController
kubernetes:go-client
informers:go-client
 
main:resourceMonitor=resourceMonitor.new(cfg, resync, controller)
resourceMonitor:kubeClient=kubernetes.NewForConfig(cfg)
kubernetes:kubeClient=kubeClient.new(cfg)
resourceMonitor:resourceInformer=informers.NewSharedInformerFactory(kubeClient,resync)
informers:resourceInformer=resourceInformer.new(kubeClient,resync)
main:>resourceMonitor.Run(stopCh)
[c:loop]
    resourceMonitor:>resourceInformer.Start(stopCh)
    resourceInformer:// Updating cache with resources
    resourceInformer:// every resync period
    resourceMonitor:.sleep(resync)
    resourceMonitor:policies=controller.GetPolicies()
    [c:for policy in policies]
        resourceMonitor:selector=resourceMonitor.GetCreatingPolicySelector(policy)
        resourceMonitor:resources=resourceInformer.List(selector)
        [c:for resource in resources]
 
            [c:alt If PolicyFitsResource(policy, resource)]
                resourceMonitor:.generated_resource=newResourceFromGenerator(policy)
                resourceMonitor:kubeClient.createResourceOnCluster(generated_resource)
            [/c]
        [/c]
    [/c]
[/c]
```
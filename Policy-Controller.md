# Policy CRD
Policy is a CRD that stores the kyverno policy description.


# Policy Controller
Policy Controller watches create/update/delete operations for Policy resource and reconciles the state.

**Resource watches**:
* Policy (cache resync time: 30 seconds)
* Policy Violation (cache resync time: 30 seconds)
* MutatingWebhookConfiguration (cache resync time: 30 seconds)

**Worker goroutines**: 1

**Sync Operations:**
* **Add policy violation label :** Label selectors matching the policy name is added based on the Policy Violation spec.

* **Policy Deleted:**:
   * Remove policy aggregation record from statistics aggregator
   * Check if webhookconfiguration needs to be removed. If there are not policies with mutation and validation rules then we don't need a webhookconfiguration.
* **Claim or Release Policy Violations:** List Policy Violation resources that are owned by the policy and orphan(remove ownerReferences) the ones that no longer match our selector. If there is a Policy Violation that marches the selector, then we own the resource. ```LabelSelector "policy":<policy_name>```
* **Process Existing Resources**:
  Apply the policy on resources that match the rule resource description.
* **Reporting:**
  Generate events, policy violation 
* **Policy Status:** 
   * Update the violation count
   * Update the policy statistics 

**Cache:**
We store the ```resourceVersion``` of policy and resource for each application of policy and only apply if any one of them changes.

# Policy statistics
Mutation & Validation rules defined in Policy is applied for incoming api-requests at the webhook configuration endpoints and by the policy controller for existing resources, and Generation rules are applied by the Namespace controller. PolicyStatusAggregator exposes an interface PolicyStatusInterface that provides a function to send stats for each application.
```
type PolicyStatusInterface interface {
	SendStat(stat PolicyStat)
}
```
Internally ```SendStat``` send data to a channel exposed by ```PolicyStatusAggregator```.
On the receiving side of the channel, the aggregator implementation aggregates the information for each policy.
The policy status sync reads this aggregated data for each policy to update the ```status``` subresource.

**Worker goroutines**: 1

```
  status:
    averageGenerationRulesExecutionTime: 42.822167ms
    averageMutationRulesExecutionTime: 0s
    averageValidationRulesExecutionTime: 0s
    resourcesBlockedCount: 0
    rulesAppliedCount: 1
    violationCount: 0
```


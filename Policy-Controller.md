# Policy Controller
Policy Controller watches create/update/delete operations for Policy resource and reconciles the state.

**Resource watches**:
* Policy (cache resync time: 30 seconds)
* Policy Violation (cache resync time: 30 seconds)
* MutatingWebhookConfiguration (cache resync time: 30 seconds)

**Worker goroutines**: 1

**Sync Operations:**
* **Policy Deleted:**:
   * Remove policy aggregation record from statistics aggregator
   * Check if webhookconfiguration needs to be removed. If there are not policies with mutation and validation rules then we don't need a webhookconfiguration.
* **Claim or Release Policy Violations:** List Policy Violation resources that are owned by the policy and orphan(remove ownerReferences) the ones that no longer match our selector. If there is a Policy Violation that marches the selector, then we own the resource. LabelSelector "policy":<policy_name>
* **Process Existing Resources**:
  Apply the policy on resources that match the rule resource description.
* **Reporting:**
  Generate events, policy violation 
* **Policy Status:** 
   * Update the violation count
   * Update the policy statistics 

# Policy statistics
```
  status:
    averageGenerationRulesExecutionTime: 42.822167ms
    averageMutationRulesExecutionTime: 0s
    averageValidationRulesExecutionTime: 0s
    resourcesBlockedCount: 0
    rulesAppliedCount: 1
    violationCount: 0
```


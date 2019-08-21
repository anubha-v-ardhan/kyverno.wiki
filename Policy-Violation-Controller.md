# Policy Violation
Policy Violations are generated when existing resources do not comply with a policy. Whenever there is an event(create/update/remove) for policy, we will process this policy against the matched existing resources. If there is any change (returned JsonPatch is not empty), we will add a violation to policy to indicate that.

The scenario when violation occures:

There is some resource on the cluster
New policy is created and it has either mutation or validation block
Violation Monitor gets from cluster a set of resources matching policy rule
Violation will be created with the following case:
If resource violates the mutation rule
If resource does not pass validation

# Policy Violation Controller
Policy Violation controller manages the lifecycle for a policy violation.

**Watches resources:**
* Policy Violation(cache re-sync time: 30 seconds)

**Worker goroutines:** 1

**Sync Operations:**
* **Remove Inactive Policy Violations:**
  If the corresponding resource was deleted then we deleted the policy violation resource as a part of the cleanup. If the policy is removed then the GC cleans the policy violation as the policy resource is the owner.
* **Last Update Timestamp:**
  Update the "lastUpdateTime" in the status subresource.
 
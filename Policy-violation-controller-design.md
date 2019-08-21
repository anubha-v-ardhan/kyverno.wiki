Policy Violation controller manages the lifecycle for a policy violation.

**Watches resources:**
* Policy Violation(cache re-sync time: 30 seconds)

**Worker goroutines:** 1

**Sync Operations:**
* **Remove Inactive Policy Violations:**
  If the corresponding resource was deleted then we deleted the policy violation resource as a part of the cleanup. If the policy is removed then the GC cleans the policy violation as the policy resource is the owner.
* **Last Update Timestamp:**
  Update the "lastUpdateTime" in the status subresource.
 
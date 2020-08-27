# Generate-Policy controller
Manages the application of ```generate``` rules on resources.

**Watches resources:**
- GenerateRequest
- Namespace(re-evaluates policy on namespace resource updates, support for other resources to be added in future)

**Worker goroutines:** 1

**Sync operation:**
* **Each GenerateRequest:**
   * Check if the resource specified in GenerateRequest has been created
   * Re-evaluate the ```generate``` rules as the resource might have been updated after the `GenerateRequest` was created.
   * Apply the generate rule on the resource
      * Data(create the resource based on the spec specified in the policy). If the resource already exists then check the content of the existing resource to make sure the fields specified in policy are present in the resource.
      * Clone(create a copy of the reference resource)
   * If the rules apply successfully, set the status of GenerateRequest to `Completed`, else set status as `Failed` with the reason for failure.
   * If a generated policy has synchronize is false then administrators can update or delete the generated resource directly or else If you enable synchronization that means that Kyverno will manage your generated resources and administrators can only update/delete a resource from the policy. All direct actions on generated resources will be blocked by the kyverno. And in case of clone rule, the cluster-admin can update/delete generated resources from the source resources.


**Cleanup operation**
* **Each GenerateRequest:**
  * If the corresponding `Policy` has been deleted, remove the `GenerateRequest` resource.
  * `GenerateRequest.Status.State==Completed`
     * If the resource has been deleted, then remove the `GenerateRequest` resource.
  * `GenerateRequest.Status.State==Failed`
     * If the resource `creationTimeStamp` is greater than `2` minutes then remove the `GenerateRequest` resource. 
  * if policy has synchronize `true` then delete all generated resource or else skip the process
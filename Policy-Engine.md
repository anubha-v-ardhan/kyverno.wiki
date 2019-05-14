# About
Policy Engine is the component to process policies on the resources. 
As the policy application is possible from multiple points, 1) admission controller, 2) policy controller, 3) CLI test tool, it would be ideal to have a package with all the policy processing logic and decouple the other components. 
The implementation also simplifies the generation of violations and events for different policy rules. 

# Method
The policy-engine package exposes standalone functions to process policies, return processed patches, violations and events if necessary.

* Mutate
* Validate
* Generate

```
Mutate(policy kubepolicy.Policy, rawResource []byte, gvk metav1.GroupVersionKind) ([]mutation.PatchBytes, Violations, Events)
Validate(policy kubepolicy.Policy, rawResource []byte, gvk metav1.GroupVersionKind) (bool, Events)
Generate(policy kubepolicy.Policy, rawResource []byte) (generator *kubepolicy.Generation, namespace string, err error)
```
Detailed implementation documented in [#23](https://github.com/nirmata/kube-policy/issues/23).

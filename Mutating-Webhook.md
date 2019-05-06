### Purpose
Mutating Webhook receives Admission Request from Kubernetes. This request contains resource to be mutated. This webhook tries to mutate the resource due to the policy. If path to item for mutation, that is mentioned in policy, does not exist, webhook disallows resource creation.

### Description
Policy has several ways to mutate the resource:
* [Mutation overlays](https://github.com/nirmata/kube-policy/wiki/Mutation-Overlay)
* Patches

Patches are implemented due to the JSON-patch specification ([RFC6902](https://tools.ietf.org/html/rfc6902)). 
Overlays are more user-friendly - they look like resource in yaml, but with necessary corrections to be mutated.
### Purpose
Mutating Webhook receives Admission Request from Kubernetes. This request contains the resource to be mutated/validate. This webhook is used to mutate as well as validate the resource, as prior to Kubernetes 1.15 (major release), [kubectl scale command would fail with validating webhook](https://github.com/nirmata/kyverno/issues/253). The Kyverno controller process mutate rule first then validate rule, the webhook disallows resource creation if any of the rules fail.

### Description
Policy has several ways to mutate the resource:
* [Mutation overlays](https://github.com/nirmata/kube-policy/wiki/Mutation-Overlay)
* Patches

Patches are implemented due to the JSON-patch specification ([RFC6902](https://tools.ietf.org/html/rfc6902)). 
Overlays are more user-friendly - they look like resource in yaml, but with necessary corrections to be mutated.
### Purpose
Mutating Webhook receives Admission Request from Kubernetes. This request contains the resource to be mutated/validate. This webhook is used to mutate as well as validate the resource, as prior to Kubernetes 1.15 (major release), [kubectl scale command would fail with validating webhook](https://github.com/nirmata/kyverno/issues/253). The Kyverno controller process mutate rule first then validate rule, the webhook disallows resource creation if any of the rules fail.

### Description
Mutating webhook is registered dynamically. It only registers to the cluster if mutate or validate policy presents. If none of the mutate or validate policy exist in the cluster, the webhook is deregistered.

Webhook is registered when:
1. First mutate/validate policy deploy to the cluster
2. Mutate/validate policy exist but no webhook presents in the cluster, this could happen when CRD and Kyverno controller is deployed separately


This webhook registration is managed in webhook server as well as policy controller. The mutating webhook is registered/deregistered in the webhook server as it is the first component sees the policy creation/deletion. The state of mutating webhook is maintained in the policy controller as it resyncs the policy. 


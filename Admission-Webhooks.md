### About
`kube-policy` webhooks are implementation of Kuberenetes core feature - [Admission Webhooks](https://kubernetes.io/docs/reference/access-authn-authz/extensible-admission-controllers/#what-are-admission-webhooks)
They are responsible for hooking resource creation and resource update before it happens on cluster.
There are two hook types:
* [Mutating Webhook](https://github.com/nirmata/kube-policy/wiki/Mutating-Webhook). Responsible for applying changes to resource that is being created (if necessary). Can disallow resource creation.
* Validating Webhook. Responsible for checking resource content with some rules. Must disallow resource creation, if check fails.

Validating webhook executes after mutating webhook.

### Registration
`kube-policy` project runs inside cluster and registers Admission Webhooks on its own. It fills `admissionregistration.Webhook` struct with service info (reference to service resource and path) and creates MutatingWebhookConfiguration (ValidatingWebhookConfiguration) resource to register our webhooks.

After `kube-policy` has stopped, corresponding MutatingWebhookConfiguration and ValidatingWebhookConfiguration must be deleted from the cluster. So we added `kube-policy deployment` as owner reference for this configs.

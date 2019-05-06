### About
Admission Webhooks are responsible for hooking resource creation and resource update before it happens on cluster.
There are two hook types:
* Mutating Webhook. Responsible for applying changes to resource that is being created (if necessary). Can disallow resource creation.
* Validating Webhook. Responsible for checking resource content with some rules. Must disallow resource creation, if check fails.

### Registration
`kube-policy` project runs inside cluster and registers Admission Webhooks on its own. It fills `admissionregistration.Webhook` struct with service info (reference to service resource and path) and creates WebhookConfiguration resource to register our webhooks.
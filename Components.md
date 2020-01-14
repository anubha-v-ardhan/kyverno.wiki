* **Policy Controller** (`/pkg/policy`) manages Policy CR and applies policies on existing resources
* **Policy Violation Controller** (`/pkg/policyviolation`) manages policy Violation CR and cleanup
* **Generate-Policy Controller** (`/pkg/generate`) watches GenerateRequest resource and applies ```generate``` rules to the resource.
* **WebHooks Server** (`/pkg/webhooks`) implements connection between Kubernetes API server and **Mutation/Violation WebHooks**
* **Engine** (`/pkg/engine`) contains the core code for applying Nirmata policies for validation and mutation of the resources
* **Dynamic Client** (`/pkg/dclient`) allows kyverno to communicate with Kubernetes API server for resource management in a cluster.
* **CLI** (`/pkg/kyverno`) allows you to use power of kyverno out of the cluster and test the results of its work.
* **Events** (`/pkg/event`, `/pkg/violation`) allows kyverno to create Kubernetes Events in case of policy violations and special records as a part of policies status

The program initializes the configuration of the client API Kubernetes and creates an HTTPS server with a webhooks for resource mutation and validation. When a resource is created in a cluster for various reasons, the Kubernetes core sends a request for a mutation of this resource to the webhook. The policy controller manages the objects of the policies created in the cluster and is always aware of which policies are currently in effect: information on the policies is available on the webhook due to the policy controller. The request to create a resource contains its full definition. If the resource matches to one or more of the current policies, the resource is mutated in accordance with them. Then the Kubernetes API server calls the validation webhook, and kyverno compares it with the desired resource from the policy. If the resource does not fit the policy, it will not be created in the cluster.

[i76]: https://github.com/nirmata/kyverno/issues/76
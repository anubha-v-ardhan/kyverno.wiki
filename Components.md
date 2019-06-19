* **Policy Controller** (`/controller`) allows defining custom resources which can be used in your Kubernetes cluster
* **WebHooks Server** (`/server`) implements connection between Kubernetes API server and **Mutation WebHook**
* **Mutation WebHook** (`/webhooks`) allows applying Nirmata policies for validation and mutation of the certain types of resources (see the list below)
* **Kube Client** (`/client`) allows other components to communicate with Kubernetes API server for resource management in a cluster.
  * Implemented dynamic client to work on unstructured/JSON resources instead of the typed versions. 
  * Supported resources are queried from the kube-apiserver to support new CRDs.(internal cache refresh yet to be implemented [#76][i76]).
  * Provides a mock client, which can be pre-loaded with resources and registered resources for unit testing.
 
* **Initialization functions** (`/init.go`, `/utils`) allow running the controller inside the cluster without deep pre-tuning

The program initializes the configuration of the client API Kubernetes and creates an HTTPS server with a webhook for resource mutation. When a resource is created in a cluster for various reasons, the Kubernetes core sends a request for a mutation of this resource to the webhook. The policy controller manages the objects of the policies created in the cluster and is always aware of which policies are currently in effect: information on the policies is available on the webhook due to the policy controller. The request to create a resource contains its full definition. If the resource matches to one or more of the current policies, the resource is mutated in accordance with them.

[i76]: https://github.com/nirmata/kyverno/issues/76
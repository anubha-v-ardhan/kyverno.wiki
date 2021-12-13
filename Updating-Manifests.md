Here are the steps to update the installation YAML files and Helm chart:

## Resource YAMLs

1. Update the Kyverno Deployment in `configs\manifest`.
2. Update the Kyverno Service and other resources in `configs\k8s-resource`

During a build the `make kustomize-crd` targets will generate and kustomize resources from these definitions.

## Helm Charts

Update `charts\kyverno\templates` and `charts\kyverno\crds`.

## CRDs

After updating API structures (e.g. in `https://github.com/kyverno/kyverno/tree/main/api/kyverno/v1`) run `make kyverno-crd` to generate CRD YAMLs, and then `make kustomize-crd` to update the manifests.


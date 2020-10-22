# Updating Manifests

Here are the steps to update the installation YAML files and Helm chart:

## YAMLs

1. Update the Kyverno Deployment in `definitions\manifest`.
2. Update the Kyverno Service and other resources in `definitions\k8s-resource`

During a build the `make release` and `make kustomize-crd` targets will generate and kustomize resources from these definitions.

## Helm Charts

Update `charts\kyverno\templates` and `charts\kyverno\crds`.


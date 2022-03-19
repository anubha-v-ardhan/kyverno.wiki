**\*\*Scenario tests are deprecated. Please use CLI tests going forward. For documentation on how to write CLI tests, see [here](https://kyverno.io/docs/kyverno-cli/).\*\***


A lightweight testing framework is available to check if the policy engine processing by providing policy & resources to be applied on as the input, and the expected output as a result.

Scenario file format:
```
input:
  policy: <path policy.yaml>
  resource: <path resource.yaml>
  load_resource:
    - <path resource1.yaml>
    - <path resource2.yaml>
expected:
  mutation:
    patched_resource: <path resource_expected.yaml>
    reason: Success
  validation:
    reason: Success
  generation:
    resources: 
    - <path generated_resource.yaml>
    - <path generated_resource.yaml>
```
Input section specifys the policy and the resource that the policys is to be applied on. The generate rule in clone mode requires resource to pre-exist to clone from, these resources are specified in the load_resource section. Internally a mock client is created to operate on these resources.

The expected section specifies the predicted output after the policy is applied.
* Mutation:
  * patched_resource: Compare the resource patched by the policy engine against the one specified here.
  * reason: Success or Failure of the policy engine application. (more detailed checks on rules and conditions will be supported in future)
* Validation:
  * reason: Success or Failure of the policy engine application. (more detailed checks on rules and conditions will be supported in future)
* Generation:
  * resources: Check if the resources specified here were generated after the generate rule on the policy was applied. (currently, the only way to check if the generate rule was successful is either log or checking if the resource is created)

Examples:

* Generate
```
input:
  policy: examples/generate/policy_basic.yaml
  resource: examples/generate/namespace.yaml
  load_resources:
    - examples/generate/configMap_default.yaml
expected:
  generation:
    resources:
      - test/output/cm_default_config.yaml
      - test/output/sc_mongo_cred.yaml
```
The policy clones 'configMap_default' configMap and generates a new configMap which is compared against cm_default_config.yaml. The policy also generates a Secret which is verified against sc_mongo_cred.yaml.

* Mutate
```
input:
  policy: examples/mutate/overlay/policy_imagePullPolicy.yaml
  resource: examples/mutate/overlay/nginx.yaml
expected:
  mutation:
    patched_resource: test/output/op_overlay_nginx.yaml
    reason: Success
```
The policy applies an overlay on the deployment specified in nginx.yaml and compares the result against 'op_overlay_nginx.yaml'

* All the paths are relative to the project directory(we prefix if with GOPATH & project path ).
* The scenario tests are triggered as unit tests.
* Scenarios for examples are mentioned at /test/scenarios/
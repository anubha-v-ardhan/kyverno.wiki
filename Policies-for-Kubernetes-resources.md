### About
Policy is the keystone in kube-policy project. 
It is the way to control resource that allows changing and checking resources for some rules during creation.

The policy is a Kubernetes custom defined resource. Policy Controller implements the management of our resources. See Policy Controller to learn more.

The policy contains a list of rules, each of which governs the behavior of the policy engine in relation to the single Kind of resources. In one policy there can be any number of rules, and each of the rules can contain mutation, validation and generation elements for the target resource. The rules are executed in the order they are declared in the YAML policy file.

When a policy is created, it is applied to all the existing resources for which it was created. If the resource does not comply with the policy, a violation record is created in the policy and the corresponding event for the resource that does not comply with the policy. See Policy Violation for more details.

When user tries to create some resource it goes through Admission Webhooks first, undergoing mutations and validations using policies. See Admission Webhooks for more details. 

### Policy example
```yaml
apiVersion : policy.nirmata.io/v1alpha1
kind : Policy
metadata :
  name : policy-v2
spec :
  # The list of rules.
  rules:
    ### Rule must have a name
    - name: "Deployment of *nirmata* images"
 
 
      ### Each rule represents the policy for the specific resource described by "resource" field.
      resource:
        kind: Deployment
        # Name is optional. By default validation policy is applicable to any resource of supported kind.
        # Name supports wildcards * and ?
        name: "*nirmata*"
        # Selector is optional. By default validation policy is applicable to any resource of supported kind.
        # Selector supports wildcards * and ?
        selector: <resources_selector>
 
 
      ### mutation field contains features for resource mutation. Mutation is performed before validation.
      mutate:
        # Overlay is the desired state of resource. The original values of the fields in resource definitions will be replaced by values from overlay.
        # If the field in original resource does not exist, it will be added with value from the overlay.
        overlay:
          spec:
            replicas: 2
            revisionHistoryLimit: 7
            template:
              spec:
                containers:
                # The "image" field is the anchor for mutation of the object in containers list.
                # The next definition means that every image which starts from "nirmata.io" will have the desired properties:
                # i.e. imagePullPolicy="Always" and "container port 443" properties will be added to every container which image path starts from "nirmata.io".
                - (image): "nirmata.io*"
                  imagePullPolicy: "Always"
                  ports:
                  - containerPort: 443
        # Patches are applied after overlay
        patches:
        # This patch adds sidecar container to every deployment that matches this policy
        - path: "/spec/template/spec/containers/0/"
          op: add
          value:
            - image: "nirmata.io/sidecar:latest"
              imagePullPolicy: "Always"
              ports:
              - containerPort: 443
 
 
      ### validate field contains features for resource validation.
      # In this example validation checks:
      # 1. Whether the app label is specified
      # 2. Basic Deployment properties + check whether the containers with "latest" version have imagePullPolicy: "Always" and opened port 443 or 6443.
      # If the actual resource definition doesn't match the next pattern, validation will fail
      validate:
        # Message is optional. It will be added to the generated message if present.
        message: "The message why this validation is important"
        pattern:
          metadata:
            labels:
              # validate supports wildcard characters ? and * in string values.
              # ? - any single character
              # * - any characters (with length from 0 to infinity)
              # The next expression means that the "app" label should be explicitly set to the resource before creation
              app: "?"
          spec:
            # The example of logical expression for integers.
            # Supported operators:
            #  < (less)
            #  > (greater)
            #  ! (not)
            #  | (or)
            # integer value without operator (equals).
            replicas: !0
            revisionHistoryLimit: >5
            template:
              spec:
                containers:
                # Any field value in parentheses is an anchor and is used as the "if" block for all expressions in clild tree
                # The next expression means, that the policy expects images with "latest" version in the list of containers
                - (image): "*:latest"
                  # This expression means that the image with "latest" version should have "Always" value in imagePullPolicy field
                  imagePullPolicy: "Always"
                  ports:
                  # This expression means that the container from image with "latest" version should have ports 443 or 6443
                  - containerPort: 443|6443
 
 
    ### The Policy can contain several resources.
    # In the next example the same "policy-v2" manages namespaces by generating config maps and secrets for them.
    - name: "Generators for all namespaces"
      resource:
        # Name and selector is not set, so this rule is applicable to all namespaces.
        kind: Namespace
      # Generators is only supported for namespaces. Each resource listed below will be generated in every created namespace
      generate:
        # Supported kinds are:
        #  ConfigMap
        #  Secret
      - kind: ConfigMap
        name: generated-config-map
        # Copy from defines the original resource which will be copied to the new namespace.
        # If <namespace> is not specified, the resource will be copied from default namespace.
        copyFrom:
          namespace: default
          name: sample-config-map
        # Data represents the content of new resource.
        # If both copyFrom and data are specified, then the resource will be copied first, and then changes will be applied to it according to the "data" field.
        data:
          foo: bar
          app.properties: /
            foo1=bar1
            foo2=bar2
          ui.properties: /
            foo1=bar1
            foo2=bar2
        # The next field defines the labels that will be added to the created resource.
        # If these labels are already exist in original resource (defined in copyFrom), they will be replaced
        labels:
          origin: "default/sample-config-map"
          otherLabel: some-useful-value
         
### Status contains logs
status:
  # logs are sorted by timestamp in order from new to old
  log:
    - timestamp: "2018-02-15T14:37:36Z"
      # Format: 'SUCCESS/FAILED/<other> rule_name feature_name'
      event: 'FAILED "Generators for all namespaces" generate'
      resource: 'new-namespace'
      message: 'Cannot find resource "default/sample-config-map"'
    - timestamp: "2018-02-15T14:37:37Z"
      event: 'SUCCESS'
      resource: 'default/deployments/test2'
      message: 'Successfully created'
    - timestamp: "2018-02-15T14:37:38Z"
      event: 'FAILED "Deployment of *nirmata* images" validate'
      resource: 'default/deployments/test1'
      message: '"spec/template/spec/containers/image" should have the "*:latest" format. Actual: "image:v1"'
  violations:
    - created: "2018-02-15T14:37:38Z"
      kind: Deployment
      resource: default/test1
      rule: "Deployment of *nirmata* images"
      message: '"spec/template/spec/containers/image" should have the "*:latest" format. Actual: "image:v1"'
```
### Hierarchical scheme
The hierarchical scheme of the policy is as follows below. Use this scheme for writing validation block in Policy CRD file. 

```yaml
spec:
  rules:
  - name: string
    resource:
      kind: string
      name: string
      selector: <selector-object>
    mutate:
      overlay:
        <any-object>
      patches:
      - path: string
        op: string
        value: <any-object>
    validate:
      message: string
      pattern:
        <any-object>
    generate:
    - kind: string
      name: string
      copyFrom:
        namespace: string
        name: string
      data: map[string]string
      labels: map[string]string
status:
  log:
    - timestamp: time.Time
      event: string
      resource: string
      message: string
  violations:
    - created: time.Time
      kind: string
      resource: string
      rule: string
      message: string
```
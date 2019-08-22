### About

Policy validation block is designed for validation of new (and possibly existing) resources in Kubernetes cluster. `kyverno` uses [Admission Webhook](https://kubernetes.io/docs/reference/access-authn-authz/extensible-admission-controllers/#configure-admission-webhooks-on-the-fly) to allow or deny resource creation (and possibly resource changing).

The main idea is in the usage of patterns for the requested resource. If the resource which is created (or, possibly, changed) in the cluster have supported Kind and matches the pattern, its creation (or changing) is allowed, otherwise - denied. `anyPattern` is used to support multiple patterns, when defined, the validate rule passes if at least one pattern satisfies. Either `pattern` or `anyPattern` is allowed in a validate rule, they cannot be declared in the same rule.

### Principles
1. Validation checks only fields that explicitly defined, any undefined field is treated as wildcard *. This is the common rule for every part of the policy except Kind in the policy description: the list of supported resources controlled by the policies is declared in kyverno speification.
2. What is defined in "validate" should exist in the requested resource. If some field is described in "validate" with any value (except *, which is useless), and it is not contained in the requested resource, the validation will fail.
3. The validation of siblings is performed only when one of the fields is matching his value in "validate". Use parentheses property to explicitly define the main field for which siblings and children will be checked.
4. The validation of children fields is performed only if the parent object matches the condition.

### Supported patterns
#### Wildcards
Next wildcard operations are supported:
1. `*` - any number of any characters
2. `?` - one any character

#### Operators
Next operators are supported:
1. `<`, `>`, `>=`, `<=`, `!` - relational operators
2. `|` - logical operator
3. For equality use no operator: `5 | 10` - this operator means that value can be 5 or 10.
### Definition

```yaml
apiVersion : kyverno.io/v1alpha1
kind : Policy
metadata :
  name : example-policy
spec :
  rules:
  # General description
  - name: "<rule name>"
      match: # resources that are to be included
        resources:
          kinds: # Required, list of kinds
          - <some_kind>
          - <other_kind>
          name: <resource_name> # Optional, supports wildcards
          namespaces: # Optional, list of namespaces
          - <namespace>  
          - <namespace>  
          selector: <resources_selector> # Optional
      exclude: # resources that need to be excludes
        resources:
          kinds: # Required, list of kinds
          - <some_kind>
          - <other_kind>
          name: <resource_name> # Optional, supports wildcards
          namespaces: # Optional, list of namespaces
          - <namespace>  
          - <namespace>  
          selector: <resources_selector> # Optional
      # The simplest condition which checks label "app"
      validate:
        # Message is optional. The controller should show well-readable message by default.
        message: "Message why the current resource can't pass the validation"
        pattern:
          metadata:
            labels:
              # validate supports wildcard characters ? and * in string values.
              # ? - any single character
              # * - any characters (with length from 0 to infinity)
              # The next expression means that the "app" label should be explicitly set to the resource before creation
              app: ?
           
    # Check some Deployment properties + check whether the containers with "latest" version have imagePullPolicy: "Always".
    - name: "image pull policy check"
      match: 
        resources:
          kinds:
          - Deployment  # Matched for all deployments
      # The main fields of objects inside lists, which will be checked for neighboring and child fields.
      # If these fields don't set, every object field considered main: if the current example doesn't contain    
      validate:
        pattern:
          spec:
            replicas: !0
            revisionHistoryLimit: >5
            template:
              spec:
                containers:
                # Any field value in parentheses is an anchor and is used as the "if" block for all expressions in child tree
                # The next expression means, that the policy expects images with "latest" version in the list of containers
                - (image): "*:latest"
                  # This expression means that the image with "latest" version should have "Always" value in imagePullPolicy field
                  imagePullPolicy: "Always"
                  ports:
                  # This expression means that the container from image with "latest" version should have ports 443 or 6443
                  - containerPort: 443|6443
status:
  log:
  - timestamp: "2018-02-15T04:05:45Z"
    event: 'FAILED "Deployment of *nirmata* images" validate'
    resource: 'default/deployments/test1'
    message: '"spec/template/spec/containers/image" should have the "*:latest" format. Actual: "image:v1"'
  ...
 
### Specific validations ###
     
    # 1. Allow container from a list of registries
spec:
  rules:
    - resource:
        kind: Deployment
      validate:
        pattern:
          template:
            spec:
              containers:
              # Checks if the image path of "privateApp" container starts with "https://private.registry.io" OR "https://another-private.registry.io"
              # If some property contains operator | as a normal part of its value, it should be escaped by backslash: "\|".
              - name: privateApp
                path: "https://private.registry.io*|https://another-private.registry.io*"
               
    # 2. Check whether probe intervals are greater than 10s
    - name: "check probe intervals"
      match:
        resources:
          kinds:
          - Pod
      validate:
        pattern:
          containers:
          # In this case every object in containers list will be checked for pattern
          - (name): *
            livenessProbe:
              periodSeconds: >10
     
    # 3. Disallow hostPath in volumes
    - name: "disallow hostPath in volumes"
      match:
        resources:
          kinds:
          - Pod
      validate:
        pattern:
          volumes:
          - (name): *
            hostPath: null
           
    # 4. Disallow nodePort is services
    - name: "disallow nodePort in services"
      match:
        resources:
          kinds:
          - Service
      validate:
        pattern:
          spec:
            ports:
            - port: *
              nodePort: null
             
    # 5. Disallow memory resource requests > 8Gi
    - name: "diallow memory resource requests"
      match:
        resources:
          kinds:
          - Pod
      validate:
        pattern:
          spec:
            containers:
            - (name): *
              resources:
                requests:
                  # If the value contains a logical operator, the integer after it will be checked. Not numeric characters will be a part of pattern.
                  # The OR operator can combine the patterns with logical expressions and text patterns.
                  memory: "<9Gi|<8193Mi"
```

### Checking that at least one element in array satisfies the pattern
You can specify **^(key)** anchor to tell policy that at least one element in array must satisfy this pattern.

##### Base
```yaml
apiVersion: v1
kind: Endpoints
metadata:
  name: test-endpoint
  labels:
    label: test
subsets:
- addresses:
  - ip: 192.168.10.171
  ports:
  - name: secure-connection
    port: 443
    protocol: TCP
  - name: stream-connection
    port: 80
    protocol: UDP
  - name: usual-connection
    port: 8080
    protocol: TCP
```
##### Pattern
```yaml
apiVersion: kyverno.io/v1alpha1
kind: Policy
metadata:
  name: policy-endpoints
spec:
  rules:
  - name: "rule"
    match:
      resources:
        kinds:
        - Endpoint
    validation:
      pattern:      
        subsets:
        - addresses:
          - ip: 192.168.10.171
          ports:
          - ^(name): *-connection
            port: 80
```
### Allow OR across overlay pattern

```yaml
apiVersion: kyverno.io/v1alpha1
kind: Policy
metadata:
  name: check-container-security-context
spec:
  rules:
  - name: check-root-user
    exclude:
      resources:
        namespaces: 
        - kube-system
    match:
      resources:
        kinds:
        - Pod
    validate:
      message: "Root user is not allowed. Set runAsNonRoot to true."
      # anyPattern checks if at least one pattern is satisfied
      anyPattern:
        - spec:
            securityContext:
              runAsNonRoot: true
        - spec:
            containers:
            - name: "*"
              securityContext:
                runAsNonRoot: true
```
This pattern means next:
* Array **ports** must have at least one element with name *-connection pattern
* All other keys of this elements must pass validation due to the pattern
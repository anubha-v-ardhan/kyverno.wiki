### About
Policy has `generate` block. It can be used for resource generation in new namespace after it has been created.

Scenario:
1. Namespace creation has started.
2. Kubernetes call Admission Webhooks for new namespace.
3. After mutations are applied and validations are passed, generation begins.
4. All the resources described in `generate` block will be created in new namespace.

The list of supported resources for genereation:
* ConfigMap
* Secret

Generation will work only for namespaces. If kind differs from namespace, `generate` block is skipped

### Definition
```yaml
apiVersion: policy.nirmata.io/v1alpha1
kind: Policy
metadata:
  name: policy-v2
spec:
  rules:
    - name: <string>
      resource:
        kind: Namespace
      generate:
      - kind: string
        name: string
        copyFrom:
          namespace: string
          name: string
        data: map[string]string
        labels: map[string]string
```

### Example
ConfigMap template in default namespace:
```yaml
apiVersion: v1 
kind: ConfigMap 
metadata:
  name: example-configmap 
data:
  database: mongodb
  database_uri: mongodb://localhost:27017
  keys:
  - 771 
  - 42
```

Policy that generates ConfigMap for new namespaces:
```yaml
apiVersion: policy.nirmata.io/v1alpha1
kind: Policy
metadata:
  name: policy-v2
spec:
  rules:
  - name: "Generators for all namespaces"
    resource:
      kind: Namespace
    generate:
    - kind: ConfigMap
      name: generated-config-map
      copyFrom:
          namespace: default
          name: example-configmap 
      data:
        keys:
        - 100
        - 200
```

New namespace is created with name `sample-namespace`
Generated ConfigMap:
```yaml
apiVersion: v1 
kind: ConfigMap 
metadata:
  name: generated-config-map
  namespace: sample-namespace
data:
  database: mongodb
  database_uri: mongodb://localhost:27017
  keys:
  - 100
  - 200
```
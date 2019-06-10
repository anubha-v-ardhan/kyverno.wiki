Patches to resource are done by [JSONPatch](http://jsonpatch.com/) specification. The patches are listed in the `patch` list of the `mutate` feature:
```yaml
apiVersion: policy.nirmata.io/v1alpha1
kind: Policy
metadata:
  name: <policy-name>
spec:
  rules:
  - resource:
      ...
    mutate:
      patch:
        path: <path-to-value-in-resource-definition>
        # Supported pathes are: add | replace | remove
        op: <JSONPatch operation>
        value: <any-value>
```

You can use patches to add/replace/remove values in certain places of the resource. The next example will replace value of the label `test` to `changed`. Remember, that the patching will fail if this label is not exists in original resource definition:
```yaml
apiVersion: policy.nirmata.io/v1alpha1
kind: Policy
metadata:
  name: simplest-patch
spec:
  rules:
  - resource:
      kinds:
      - Deployment
    mutate:
      patch:
        path: "metadata/labels/test"
        op: replace
        value: changed
```

Pathes support addition/replacing of complex definitions inside resource definition. The next policy example adds complete subset to the Endpoints definitions:
##### Base
```yaml
apiVersion: v1
kind: Endpoints
metadata:
  name: test-endpoint
  labels:
    label : test
subsets:
- addresses:
  - ip: 192.168.10.171
  ports:
  - name: secure-connection
    port: 443
    protocol: TCP
```
##### Patch with addition
```yaml
apiVersion: policy.nirmata.io/v1alpha1
kind: Policy
metadata:
  name: policy-endpoints
spec:
  rules:
  - resource:
      # Applied to all endpoints
      kinds:
      - Endpoints
    patch:
      path: "/subsets/0"
      op: add
      value:
      - addresses:
        - ip: 192.168.10.172
        - ip: 192.168.10.173
        ports:
        - name: insecure-connection
          port: 80
          protocol: UDP
```
##### Result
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
- addresses:
  - ip: 192.168.10.172
  - ip: 192.168.10.173
  ports:
  - name: insecure-connection
    port: 80
    protocol: UDP
```
### About
In [kuztomize](https://github.com/kubernetes-sigs/kustomize) there is a feature called overlay - it is a variant of the environment: overlay adds new details to the base, so the base can be used as a template for new environment described in overlay. For us the base is the resource which is going to be created, and the overlay - is the variant for this resource with added details. Actually, our overlay is more like a patch in kustomize, but we call the current feature 'overlay' because the patches are basic feature of Policy and act more pointedly than the overlays.

Overlay changes the raw base YAML, it doesn't take into account what Kind of resource is described in base. The mechanism of such patching shouldn't use any optimizations or workarounds for specific cases - all responsibility for building the right overlay rests with the administrator who applies the policies.

### Definition
```yaml
apiVersion : policy.nirmata.io/v1alpha1
kind: Policy
metadata:
  name: <policy-name>
spec:
  rules:
  - resource:
      ...
    mutate:
      # The start of overlay definition
      overlay:
        metadata:
          labels:
            label: <value-to-be-replaced-or-added>
        spec:
          somelist:
            # Items in parentheses will be replaced if they exist. Items without parentheses will be added
            - (name): value1
              strfield: str1
              intfield: 42
            - (fieldname2): value2
              strfield: str1
```
### Rules of the overlay application
The application of an overlay can lead to replacement or addition of some elements to the base. The rules are simple for object fields:
- If some field exists in base and in the overlay, its value should be replaced by value from the overlay.
- If overlay contains the field which is not exists in the base, then this field will be added to result.

The rules are more complicated when applying the overlay on the resource definition with the lists of objects. Basically, overlay will add the new object to existent or not existent list. **Overlay will not merge the object in list by default.** To merge such objects you should explicitly wrap this keys with parentheses, see examples for more details.

#### Simple example

It shows how to add/replace the properties of an object. The requested resource is:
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

```

The overlay is:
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
    mutate:
      overlay:
        metadata:
          labels:
            label: test-replaced
            label2: added
```
The result will be next:

```yaml
apiVersion: v1
kind: Endpoints
metadata:
  name: test-endpoint
  labels:
    label: test-replaced
    label2: added
subsets:
- addresses:
  - ip: 192.168.10.171
  ports:
  - name: secure-connection
    port: 443
    protocol: TCP
```
### Working with lists
The application of an overlay to the list without additional settings is pretty straightforward: the new items will be added to the list exсept of those that totally equal to existent items. The next example shows what will happen if you use overlay with lists on the definition with the same list:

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
##### Overlay with addition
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
    mutate:
      overlay:
        subsets:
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
  - ip: 192.168.10.172
  - ip: 192.168.10.173
  ports:
  - name: secure-connection
    port: 443
    protocol: TCP
  - name: insecure-connection
    port: 80
    protocol: UDP
```

As we see, **overlay simply adds not existent list items to existent lists**.

If you want to add some object to the list (that may be even inside a list), you should use the **patch** Policy feature instead of mutation overlays:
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
### Working with anchors
You can use overlays to merge objects inside lists using parentheses:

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
##### Overlay with addition
```yaml
apiVersion : policy.nirmata.io/v1alpha1
kind : Policy
metadata :
  name : policy-endpoints
spec :
  rules:
  - resource:
      # Applied to all endpoints
      kinds:
      - Endpoints
    mutate:
      overlay:
        subsets:
        - ports:
          - (name): secure-connection
            port: 6443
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
    port: 6443
    protocol: TCP
```
In this example the object in list **ports** was merged by field **name**.

#### Add element if it does not exist
By default when we specify some key in overlay, the value that is stored by this key will be added to requested resource, if it does not exist in this resource, or it will replace already existing value.

**+(key)** syntax allows to prevent replacing value in the target resource, if this key exists there:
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
```
##### Overlay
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
    overlay:
      subsets:
      - addresses:
        - ip: 192.168.10.171
        ports:
        - (name): *-connection
          +(port): 80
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
```

Here port is not replaced, because it already exists in base resource.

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
    protocol: TCP
```
##### Overlay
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
    overlay:
      subsets:
      - addresses:
        - ip: 192.168.10.171
        ports:
        - (name): *-connection
          +(port): 80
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
    port: 80
    protocol: TCP
```

In this example addition is successful because base resource has no port specified.
**+()** syntax can be used only in dictionaries, because it requires a key for its work.
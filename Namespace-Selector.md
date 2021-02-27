### About

Namespace selector is used to filter the resources based on its namespace labels.

Below is the example of policy with namespace selector:
```apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
 name: enforce-pod-name
spec:
 validationFailureAction: enforce
 rules:
   - name: validate-name
     match:
       resources:
         kinds:
           - Pod
         namespaceSelector:
           matchExpressions:
           - key: foo.com/managed-state
             operator: In
             values:
             - managed
     validate:
       message: "The Pod must end with -nginx"
       pattern:
         metadata:
           name: "*-nginx"
```

The above policy will make sure all the pods created in all the namespaces with label `foo.com/managed-state: managed` must end with the name `-nginx`.

### CLI Approach

Namespace selector can be passed in value.yaml, which is used to pass the variables in Kyverno CLI.

Consider the following format:
```namespaceSelector:
 - name: namespaceName
   labels:
     key: value
```

Here, namespace selector will be taken as global variables and the details can be mentioned under field ‘namespaceSelector’. We can provide namespace name as string and its labels as key value pair.
  
For testing the above in CLI use the following command:
`kubectl apply -f policy.yaml -r resource.yaml -f value.yaml`

**Example:**

Policy manifest (policy.yaml):
```apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
 name: enforce-pod-name
spec:
 validationFailureAction: enforce
 rules:
   - name: validate-name
     match:
       resources:
         kinds:
           - Pod
         namespaceSelector:
           matchExpressions:
           - key: foo.com/managed-state
             operator: In
             values:
             - managed
     validate:
       message: "The Pod must end with -nginx"
       pattern:
         metadata:
           name: "*-nginx"
```

Namespace manifest:
```apiVersion: v1
kind: Namespace
metadata:
 name: withlabel
 labels:
   foo.com/managed-state: managed
```

Pod Manifest (resource.yaml):
```kind: "Pod"
apiVersion: "v1"
metadata:
 name: nginx
 namespace: withlabel
spec:
 containers:
 - name: "test-fail"
   image: "nginx:latest"
```

value.yaml:
```namespaceSelector:
 - name: withlabel
   labels:
     foo.com/managed-state: managed
```
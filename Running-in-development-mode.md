## Running in a development environment

To run the controller using a kubeconfig you should prepare TLS key/certificate pair for webhook, which will run on localhost, and explicitly provide these files with kubeconfig to the controller. There are two steps to this:

#### Step 1: Finding the Server IP
Before running the scripts and starting the controller you will need the `server_ip` where Kyverno will be running. This is the same as the IP of your host which you can find based on your OS:


##### For Ubuntu 
Simply run `hostname -I | cut -d' ' -f1` in your terminal and you should see the `server_ip` to use when running Kyverno locally.


#### Step 2: Running Kyverno

1. Run `sudo scripts/deploy-controller-debug.sh --serverIp=<server_IP>`. This script will generate TLS certificate for the webhook server and register the webhook configurations in the cluster. Also, it registers CustomResourceDefitions used in Kyverno.
2. Start the controller using the following command: 
```
go run ./cmd/kyverno/main.go --kubeconfig ~/.kube/config --serverIP=<server_IP>:<server_port>
```
You can use any free port for `<server_port>`. If you aren't sure which port is free try typing a random four digit number :P 

Note: once the certificate is created with `serverIP`, you don't need to re-run the script when restarting Kyverno.

### Regenrating YAMLs
If you make changes to any of the CRD structs you need to run the following commands to regenerate the YAML files:
```
make customize-crd
make kyverno-crd 
```
Running `sudo scripts/deploy-controller-debug.sh --serverIp=<server_IP>` would apply these changed YAML files.

### Filter k8s resources for evaluation
The `resourceFilters` and `excludeGroupRole` are configurable through `kyverno/init-config` ConfigMap.

`filterK8sResources` can be used to specify the kind/namespace/name that is to be skipped by the admission webhook while evaluating a policy. This option can be used for dynamic resources like "Events", as they are generated often and can consume the log.

**[Deprecated]** This can also be done via the command line argument `filterK8sResources`, i.e.,
```
--filterK8sResources="[Event,*,*][*,kube-system,*][*,kube-public,*][*,kube-node-lease,*][Node,*,*][APIService,*,*][TokenReview,*,*][SubjectAccessReview,*,*][*,kyverno,*]"
```

### Troubleshooting

**1. Pulling image from private repo**

_This issue is always actual for now._

If the kyverno image is in a private repo, you should probably see **ImagePullBackOff** as a STATUS of the controller's pod. That's because the cluster lacks credentials for this repo. To add credentials to the cluster, do the next steps:
1. Delete the previous installation:

    `kubectl delete -f definitions/install.yaml`

    `kubectl delete MutatingWebhookConfiguration nirmata-kyverno-webhook-cfg`

2. Login to docker:

    `docker login`
    
    This will create `~/.docker/config.json` file with credentials
    
3. Save docker credentials to the secret:

    `DOCKER_CREDS="$(base64 ~/.docker/config.json) -w 0"`
    
    `sed "s,DOCKER_CONFIG_JSON_IN_BASE64,$DOCKER_CREDS,g" definitions/docker-registry-key.yaml > definitions/docker-creds.yaml`
    
    `kubectl create -f definitions/docker-creds.yaml`
    
4. Install controller again

    `kubectl create -f definitions/install.yaml`

**2. Taints problem when running on master node**

If your worker node is equal to the master node, and controller doesn't start, you will probably see such kind of error in its logs:

`... 1 node(s) had taints that the pod didn't tolerate ...`

To fix it execute the command:

`kubectl taint nodes --all node-role.kubernetes.io/master-`

And reinstall the controller:

`kubectl delete -f definitions/install.yaml`
    
`kubectl create -f definitions/install.yaml`

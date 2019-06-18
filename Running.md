## Running in a development environment

To run controller using a kubeconfig you should prepare TLS key/certificate pair for webhook, which will run on localhost and explicitly provide these files with kubeconfig to the controller.

1. Open your `~/.kube/config` file and copy the value of `certificate-authority-data` to the clipboard.
2. Open `crd/MutatingWebhookConfiguration_local.yaml` and replace `${CA_BUNDLE}` with the contents of the clipboard.
3. Open `~/.kube/config` again and copy the IP of the `server` value, for example `192.168.10.117`.
4. Run `scripts/deploy-controller.sh --service=localhost --serverIp=<server_IP>`, where `<server_IP>` is a server from the clipboard. This scripts will generate TLS certificate for webhook server and register this webhook in the cluster. Also it registers CustomResource `Policy`.
5. Start the controller using the following command: `sudo kyverno --cert=certs/server.crt --key=certs/server-key.pem --kubeconfig=~/.kube/config`

### Filter k8 kinds for evaluation
Using the command line argument `filterKind` you can specify the kinds that are to be skipped by the admission webhook while evaluating a policy. This option can be used for dynamic resources like "Events", as they are generated often and can consume the log.
`kyverno --filterKind "Event" --filterKind "TokenReview,ClusterRole"`

### Troubleshooting

**1. Pulling image from private repo**

_This issue is always actual for now._

If the kyverno image is in private repo, you should probably see **ImagePullBackOff** as a STATUS of controller's pod. That's because cluster lacks credentials for this repo. To add credentials to the cluster, do the next steps:
1. Delete previous installation:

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

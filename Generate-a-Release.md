The release is automated with GitHub Action. Once a new tag is pushed, it will trigger the job to publish the release page, the docker images, the Helm Release, and CLI in Krew. 

Follow these steps to generate a release:

- update `version` and `appVersion` in [charts/kyverno/Chart.yaml](charts/kyverno/Chart.yaml), `appVersion` represents the default image tag
- update tag in [definitions/kustomization.yaml](definitions/kustomization.yaml)
- run `make release`, it writes the install.yaml to `definitions/install.yaml` and `definitions/release/install.yaml`
- check-in the changes locally
- add the tag
- push all changes and tag to upstream

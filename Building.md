## Prerequisites

You need to have the go installed and configured on your machine: [golang installation](https://golang.org/doc/install).
Ensure that the GOPATH environment variable is set to the desired location (usually `~/go`).

We are using [goreturns](https://github.com/sqs/goreturns) **to format the sources** before commit.

Code generation for the CRD controller depends on kubernetes/hack, so before using code generation, execute:

`go get k8s.io/kubernetes/hack`

## Cloning

`git clone https://github.com/nirmata/kyverno.git $GOPATH/src/github.com/kyverno/kyverno`

Make sure that you use exactly the same subdirectory of the `$GOPATH` as shown above.


## Building

We are using the code generator for the custom resource objects from here: https://github.com/kubernetes/code-generator. The project files are used in `scripts/update-codegen.sh` to generate boiler-plate code.

Clone the K8s code-generator repo branch `v0.21.3` at `$GOPATH/src/k8s.io`. The branch should match the version of `client-go` used in the Kyverno go.mod.

`git clone --branch v0.21.3 https://github.com/kubernetes/code-generator.git`

The above path can be configured in the script variable `CODEGEN_PKG`.

Generate additional controller code before compiling the project:

`scripts/update-codegen.sh`

The above script overwrites `pkg/client/listers/kyverno/v1alpha1/expansion_generated.go` as recreates the files, the `expansion_generated.go` contains helper functions as an expansion to the lister interface. Do copy them from the repo.

Then you can build the controller:

`make local`
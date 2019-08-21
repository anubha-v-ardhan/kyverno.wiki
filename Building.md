## Prerequisites

You need to have the go installed and configured on your machine: [golang installation](https://golang.org/doc/install).
Ensure that the GOPATH environment variable is set to the desired location (usually `~/go`).

We are using [dep](https://github.com/golang/dep) **to resolve dependencies**.

We are using [goreturns](https://github.com/sqs/goreturns) **to format the sources** before commit.

Code generation for the CRD controller depends on kubernetes/hack, so before using code generation, execute:

`go get k8s.io/kubernetes/hack`

## Cloning

`git clone https://github.com/nirmata/kyverno.git $GOPATH/src/github.com/nirmata/kyverno`

Make sure that you use exactly the same subdirectory of the `$GOPATH` as shown above.

## Restore dependencies

Navigate to the Kyverno project dir and execute the following command:
`dep ensure`

This will install the necessary dependencies described in Gopkg.toml

## Compiling

We are using the code generator for the custom resource objects from here: https://github.com/kubernetes/code-generator

Generate additional controller code before compiling the project:

`scripts/update-codegen.sh`

The above script overwrites `pkg/client/listers/kyverno/v1alpha1/expansion_generated.go` as recreates the files, the `expansion_generated.go` contains helper functions as an expansion to the lister interface. Do copy them from the repo.

Then you can build the controller:

`make local`
## Prerequisites

You need to have the go installed and configured on your machine: [golang installation](https://golang.org/doc/install).
Ensure that the GOPATH environment variable is set to the desired location (usually `~/go`).

We are using [goreturns](https://github.com/sqs/goreturns) **to format the sources** before commit.

Code generation for the CRD controller depends on kubernetes/hack, so before using code generation, execute:

`go get k8s.io/kubernetes/hack`

## Cloning

`git clone https://github.com/kyverno/kyverno.git $GOPATH/src/github.com/kyverno/kyverno`

Make sure that you use exactly the same subdirectory of the `$GOPATH` as shown above.

## Generating the client

We are using the code generator for the custom resource objects from here: https://github.com/kubernetes/code-generator. The project files are used in `scripts/update-codegen.sh` to generate boiler-plate code.

Clone the K8s code-generator repo branch `v0.21.3` at `$GOPATH/src/k8s.io`. The branch should match the version of `client-go` used in the Kyverno go.mod.

`git clone --branch v0.21.3 https://github.com/kubernetes/code-generator.git`

The above path can be configured in the script variable `CODEGEN_PKG`.

Generate additional controller code before compiling the project:

`scripts/update-codegen.sh`

### Custom expansion

The above script generates standard Kubernetes client code for Kyverno APIs.

However some APIs support custom methods and those are added to the generated client through the **expansion** mechanism.

To add custom expansion for an API called `foo` for example, the code generator tool looks for a file called `foo_expansion.go`.
If such a file is present, it is expected to contain the expansion interfaces (`FooListerExpansion`, `FooNamespaceListerExpansion`, ...) and the implementation for the methods declared in the interfaces, based on the concrete type generated (`fooLister`, `fooNamespaceLister`, ...).

This way, the client code can be regenerated at any time, while preserving custom expansion methods.

## Building the controller

Then you can build the controller:

`make local`
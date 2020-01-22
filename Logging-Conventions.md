We use (glog)[https://godoc.org/github.com/golang/glog] for leveled logging. The following convention are to be followed for glog levels.

* glog.Errorf() - Always an Error. Stops the flow of application
* glog.Warningf() - Unexpected, but not error and application flow can continue
* glog.Infof() has multiple levels:
  * glog.V(0) - Important messages. ALWAYS visible to operator: phases of loading, notification about starting/ending of big peace of work. Examples:
    * log with notification about the policy controller is created
    * log about successful validation
  * glog.V(1) - Configuration. Logging of program parameters and changes in program's environment, for example:
    * logging of a path to used kubeconfig
    * Log with name of TLS-secret used by webhook server
  * glog.V(2) - Default level. Helps to understand exact program flow, marks for logical branches with all important information:
    * HTTP requests and exit code
    * starting of mutation by overlays or by patches with parameters
    * create/update/delete of k8 resource
    * ... and so on
  * glog.V(3) - Debug level. Information which can be used to diagnose problems, but which is not so important in normal program flow:
    * full body of admission request.
    * steps involved in each rule application
  * glog.V(4) - Trace level. Logs that can be used while developing a new component or to diagnose very complicated issues:
    * logging of all parameters of the function
    * marks in the beginning and in the end of the function
    * additional logs added to solve specific problem

The practical default level is V(2). The log levels can be changed by passing `-v=X` where X is the desired maximum level to log.


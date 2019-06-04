The following convention is to be followed for glog levels.
* glog.Errorf() - Always an Error. Stops the flow of application
* glog.Warningf() - Unexpected, but not error and application can continue
* glog.Infof() has multiple levels:
  * glog.V(0) - ALWAYS visible to operator
    * CLI argument handling
  * glog.V(1) - config information
  * glog.V(2) - default logging
    * HTTP requests and exit code
    * Policy updates from controller
    * Policy application on kinds that satisfy the conditions(name or selector matches)
      * Successful policy: policy name and resource information
      * Failure policy: policy, rule, and resource information
    * create/update/delete of k8 resource
    * failure to find any k8 resource
  * glog.V(3) - extended information
    * application of the policy on kinds that do not satisfy the conditions.
    * steps involved in each rule application
    * resource -> kind query
  * glog.V(4) - Debug level verbosity
    * Logging parts of the code that might be a potential issue and require re-work.
  * glog.V(5) - Trace level verbosity
    * understand steps the steps leading to errors and warnings
    * used for detailed troubleshooting

The practical default level is V(2). The log levels can be changed by passing `-v=X` where X is the desired maximum level to log.


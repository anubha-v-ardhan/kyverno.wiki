Logging is implemented using `sigs.k8s.io/controller-runtime/pkg/log` that provides methods to define logs.
- default log level is `2`. Can be modified by adding command-line argument `--v=<level_int>`.
- using klogr implementation.

**Identifiers:**
- WithName: Log.WithName("setup") : add "setup" as prefix.
- WithValues: Log.WithValues("key","value") : add key-value pairs.

**Error:**
```
log.Error(err,"failed due to this error","key","value)
```
Prints the stack trace where the error was defined for more details. There are no methods for fatal, `os.Exit()` needs to be called by the caller.

**Info:**
```
log.Info("information message","key","value")
log.V(4).Info("level log4","log_level","4")
```
Prints the log information based on the defined verbosity.

# Integration with TAU

## Writing TAU profiles

APEX will write TAU profiles if the `--apex:tau` option is passed to `apex_exec`.

## Integrating with TAU at runtime

APEX will pass timing events to TAU if the two libraries are loaded at the same time. To enable this feature, you would execute with `tau_exec` and enable the TAU listener in APEX with the `APEX_TAU` environment variable:
```
APEX_TAU=1 tau_exec -T serial -loadlib=./install/lib/libapex.so ./build/src/unit_tests/C++/apex_start_cpp
```

# Integration with ZeroSum

## APEX with ZeroSum

APEX can preload the ZeroSum library at runtime with the `--apex:preload` option, and the ZeroSum measurements will be passed to APEX as counter events. For example:
```
apex_exec --apex:mpi --apex:preload ${ZEROSUM_INSTALL_PATH}/lib/libzerosum-mpi.so <executable>
```
or
```
apex_exec --apex:preload ${ZEROSUM_INSTALL_PATH}/lib/libzerosum.so <executable>
```
...for non-MPI applications.

Because ZeroSum integrates PerfStubs, it can integrate with other tools that implement the tool side PerfStubs calls. For example, TAU can also preload ZeroSum:

```
tau_exec -loadlib=${ZEROSUM_INSTALL_PATH}/lib/libzerosum.so <executable>
```

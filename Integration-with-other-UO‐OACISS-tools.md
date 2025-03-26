# Integration with TAU

## Writing TAU profiles

APEX will write TAU profiles if the `--apex:tau` option is passed to `apex_exec`.

## Integrating with TAU at runtime

APEX will pass timing events to TAU if the two libraries are loaded at the same time. 

# Integration with ZeroSum

APEX can preload the ZeroSum library at runtime with the `--apex:preload` option, and the zerosum measurements will be passed to APEX as counter events. For example:
```
apex_exec --apex:mpi --apex:preload ${ZEROSUM_INSTALL_PATH}/lib/libzerosum-mpi.so <executable>
```
or
```
apex_exec --apex:preload ${ZEROSUM_INSTALL_PATH}/lib/libzerosum.so <executable>
```
...for non-MPI applications.
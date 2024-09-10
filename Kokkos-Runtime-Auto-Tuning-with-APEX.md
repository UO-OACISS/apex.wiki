# Overview
Kokkos has an API that can be used to construct a tuning context around a computational kernel, declare input variables that define the context state, declare output variables to be tuned, and request output variables when the kernel is executed. APEX includes support to use this API to tune Kokkos kernels running in any execution space, and even switch between execution spaces (i.e. choose between serial or OpenMP depending on the problem size, etc.).

# Build configuration settings
The CUDA (and possibly others) execution space has support for tuning internal Kokkos parameters for MDRange and Team policies. To enable the internal tuning support, configure Kokkos with the `-DKokkos_ENABLE_TUNING=ON` CMake variable.

To build and run the examples in this article, do the following (your compilers and Kokkos architectures/options may vary):
```
git clone https://github.com/khuck/apex-kokkos-tuning.git
cd apex-kokkos-tuning
cmake -B build \
-DCMAKE_BUILD_TYPE=RelWithDebInfo \
-DCMAKE_CXX_COMPILER=g++ \
-DCMAKE_C_COMPILER=gcc \
-DCMAKE_INSTALL_PREFIX=`pwd`/install \
-DKokkos_ENABLE_TUNING=ON \
-DKokkos_ENABLE_OPENMP=ON \
-DKokkos_ENABLE_SERIAL=ON \
-DKokkos_ENABLE_CUDA=ON \
-DKokkos_ENABLE_CUDA_LAMBDA=ON \
-DKokkos_ARCH_NATIVE=ON \
-DAPEX_WITH_CUDA=TRUE \
-DCUDAToolkit_ROOT=${CUDA} \
.
cmake --build build --parallel 16
cmake --build build --parallel --target install
```

The only APEX-specific CMake variable are the `-DAPEX_WITH_CUDA=TRUE` and `-DCUDAToolkit_ROOT=${CUDA}` options, where `${CUDA}` is assumed to be the path to a CUDA installation.

# Runtime settings
There are dozens of APEX runtime options, however there are only a few needed to enable Kokkos support and the runtime auto tuning. For convenience, we will set the `$PATH` environment variable to include the installation bin directory and the directory with the test examples:
```
export PATH=`pwd`/install/bin:`pwd`/tests:${PATH}
```
at runtime, we will use the `apex_exec` wrapper script to configure APEX, and a handful of options (only those discussed in the article are listed below):
```
[khuck@voltar apex-kokkos-tuning]$ apex_exec

Usage:
apex_exec <APEX options> executable <executable options>

where APEX options are zero or more of:
    --apex:help                   show this usage message
    --apex:csv                    enable csv text output
    --apex:tasktree               enable tasktree output
                                  (python3 with Pandas required for post-processing)
    --apex:gtrace                 enable Google Trace Events output (deprecated)
    --apex:scatter                enable scatterplot output
                                  (python required for post-processing)
    --apex:kokkos                 enable Kokkos support
    --apex:kokkos-tuning          enable Kokkos runtime autotuning support
    --apex:kokkos-fence           enable Kokkos fences for async kernels
    --apex:cuda                   enable CUDA/CUPTI measurement (default: off)
    --apex:cuda-counters          enable CUDA/CUPTI counter support (default: off)
    --apex:cuda-driver            enable CUDA driver API callbacks (default: off)
    --apex:cuda-details           enable per-kernel statistics where available (default: off)
    --apex:monitor-gpu            enable GPU monitoring services (CUDA NVML, ROCm SMI)
```
## Kokkos runtime arguments
In order to enable Kokkos internal tuning for some examples, we will use the `--kokkos-tune-internals` runtime flag, but keep in mind that this is only needed to tune Kokkos internals - some examples will tune explicitly. The difference will hopefully become obvious as we go along.

## Other Environment Variables
Other environment variables are helpful or even necessary when performing the runtime auto tuning:

| Variable  | Values | Description |
| ------------- | ------------- | ------------- |
| `APEX_KOKKOS_VERBOSE` | 0,1 | enable verbose output - useful for debugging purposes
| `APEX_KOKKOS_COUNTERS` | 0,1 | enable collection of counters during tuning
| `APEX_KOKKOS_TUNING_WINDOW` | non-zero positive integer | how many times to evaluate each configuration (minimum time is chosen as representative) |
| `APEX_KOKKOS_TUNING_POLICY` | `simulated_annealing`, `genetic_search`, `exhaustive`, `random` | search strategy option, `simulated_annealing` is default

### Note about search strategies
For Kokkos runtime auto tuning, `simulated_annealing` seems to provide a good compromise between faster convergence and avoiding a local minima. `genetic_search` can be faster to converge when dealing with many different output variables to tune (i.e. 6D View Deep Copy).

There are other OpenMP environment variables that are requested by the Kokkos runtime:

| Variable  | Values | Description |
| ------------- | ------------- | ------------- |
| `OMP_NUM_THREADS` | 1-N | the number of OpenMP CPU threads to use, where N is the number of hardware threads available on the machine. For more information, see https://www.openmp.org/spec-html/5.1/openmpse59.html#x325-5000006.2
| `OMP_PROC_BIND` | `true`, `false`, `primary`, `close`, `spread` | For details, see https://www.openmp.org/spec-html/5.1/openmpse61.html#x327-5020006.4
| `OMP_PLACES` | `threads`, `cores`, `ll_caches`, `numa_domains`, `sockets`, processor list | For details, see https://www.openmp.org/spec-html/5.1/openmpse62.html#x328-5030006.5



# Examples
The examples in this section are from https://github.com/khuck/apex-kokkos-tuning. In all of the examples, we are executing the kernels at least `Impl::max_iterations` times (set to 1000) to allow the longer search strategies (like exhaustive) to converge. Keep in mind that some examples will not converge when tuned exhaustively - the `deep_copy_6.cpp` example has to search 11^6 == 1,771,561 tiling factor combinations to converge.

## Occupancy
This example demonstrates how the __internal__ tuning can be used to set the desired occupancy for a kernel. Refer to the example https://github.com/khuck/apex-kokkos-tuning/blob/main/tests/occupancy.cpp for the following code. In this example, 

## 1D, 2D Stencil (OpenMP)

## Deep Copy

## Matrix Multiply 2D Tiling (OpenMP)

## MDRange GEMM

## Automatically Choosing a Policy and Tuning each Policy


(more coming)
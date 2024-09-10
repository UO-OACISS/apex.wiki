# Overview
Kokkos has an API that can be used to construct a tuning context around a computational kernel, declare input variables that define the context state, declare output variables to be tuned, and request output variables when the kernel is executed. APEX includes support to use this API to tune Kokkos kernels running in any execution space, and even switch between execution spaces (i.e. choose between serial or OpenMP depending on the problem size, etc.).

# Build configuration settings
The CUDA (and possibly others) execution space has support for tuning internal Kokkos parameters for MDRange and Team policies. To enable the internal tuning support, configure Kokkos with the `-DKokkos_ENABLE_TUNING=ON` CMake variable.

# Runtime settings

# Examples
The examples in this section are from https://github.com/khuck/apex-kokkos-tuning.

## 1D, 2D Stencil (OpenMP)

## Deep Copy

## Occupancy

## Matrix Multiply 2D Tiling (OpenMP)

## MDRange GEMM

## Automatically Choosing a Policy and Tuning each Policy


(more coming)
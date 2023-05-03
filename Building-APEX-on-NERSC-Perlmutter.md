The APEX CMake configuration will download and build all requested dependencies, if desired.  The easiest way to install APEX for Perlmutter is with spack, doing:

```bash
spack install apex
```

If you're not using spack, the next easiest way is to do the following:

```bash
module load papi

cwd=`pwd`
builddir=${cwd}/build
instdir=${cwd}/install

rm -rf ${builddir} ${instdir}

set -x
cmake .. -B build \
-DCMAKE_BUILD_TYPE=Release \
-DCMAKE_INSTALL_PREFIX=../install \
-DCMAKE_CXX_COMPILER=`which CC` \
-DCMAKE_C_COMPILER=`which cc` \
-DAPEX_WITH_CUDA=TRUE \
-DAPEX_WITH_LM_SENSORS=TRUE \
-DAPEX_WITH_BFD=TRUE \
-DAPEX_WITH_OTF2=TRUE \
-DAPEX_WITH_ACTIVEHARMONY=TRUE \
-DAPEX_WITH_PLUGINS=TRUE \
-DAPEX_WITH_MPI=TRUE \
-DPAPI_ROOT=${CRAY_PAPI_PREFIX} \

cmake --build build -j8
cmake --install build
```

If you are not using autotuning features or Vampir tracing, you can omit the `APEX_WITH_ACTIVEHARMONY`, `APEX_WITH_PLUGINS` and `APEX_WITH_OTF2` options.
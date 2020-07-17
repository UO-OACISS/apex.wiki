For specialized instructions, here is a link to build instructions for [building HPX and the Octotiger application on NERSC Cori Phase II (KNL)](https://github.com/STEllAR-GROUP/octotiger/wiki/Build-Instructions#build-instructions-for-hpx-with-apex-and-octotiger-on-corinersc-for-the-knls).

# Dependencies

There are a number of dependencies for HPX, and a number for APEX:

## HPX Dependencies

* Modern C++ compiler with C++11 support or better (i.e. GCC 7.3)
* MPI compiler for distributed support (optional, but recommended)
* Modern CMake (i.e. v3.15 or better)
* Boost (1.61 or better) [https://www.boost.org](https://www.boost.org)
* Portable Hardware Locality (hwloc) [https://www.open-mpi.org/projects/hwloc/](https://www.open-mpi.org/projects/hwloc/) - included with the "Open MPI" MPI implementation
* GPerftools or JEMalloc (optional heap manager with thread support, but significantly speeds up memory accesses over the system memory management)
  * [https://github.com/gperftools/gperftools](https://github.com/gperftools/gperftools)
  * [https://github.com/jemalloc/jemalloc](https://github.com/jemalloc/jemalloc)

## APEX Dependencies for HPX support

* PAPI [https://icl.utk.edu/papi/](https://icl.utk.edu/papi/)
* OTF2 [https://www.vi-hps.org/projects/score-p/index.html](https://www.vi-hps.org/projects/score-p/index.html)

# Getting the code

HPX will automatically download APEX as a dependency, so once the above dependencies are installed, download the HPX source code:

```bash
git clone --branch stable --depth 1 https://github.com/STEllAR-GROUP/hpx.git
```

HPX has many branches and deep history, so to speed up the clone and save disk space, be specific:

```bash
git clone --branch stable --depth 1 https://github.com/STEllAR-GROUP/hpx.git
```

# Configuring and building HPX with APEX support

Here's an example for how to build HPX without MPI and with APEX support on an OSX laptop, using [Spack](https://github.com/spack/spack) to manage dependencies:

```bash
#!/bin/zsh -e

. ${HOME}/spack/share/spack/setup-env.sh
spack load cmake
spack load boost
spack load gperftools
spack load hwloc@2.2.0%clang@11.0.3-apple~cairo~cuda~gl~libudev+libxml2~netloc~nvml~pci+shared
spack load otf2@2.2%clang@11.0.3-apple

if [ -d build ] ; then
    rm -rf build
fi
mkdir build
cd build

cwd=`pwd`
boost=`spack location -i boost`
gperftools=`spack location -i gperftools` \
hwloc=`spack location -i hwloc@2.2.0%clang@11.0.3-apple~cairo~cuda~gl~libudev+libxml2~netloc~nvml~pci+shared`
otf2=`spack location -i otf2@2.2%clang@11.0.3-apple`

cmake \
-DCMAKE_CXX_COMPILER=`which g++` \
-DCMAKE_C_COMPILER=`which gcc` \
-DCMAKE_BUILD_TYPE=RelWithDebInfo \
-DBOOST_ROOT=${boost} \
-DTCMALLOC_ROOT=${gperftools} \
-DHPX_WITH_MALLOC=tcmalloc \
-DHWLOC_ROOT=${hwloc} \
-DCMAKE_INSTALL_PREFIX=${cwd}/install \
-DHPX_WITH_THREAD_IDLE_RATES=ON \
-DHPX_WITH_PARCELPORT_MPI=OFF \
-DHPX_WITH_TOOLS=ON \
-DHPX_WITH_TESTS=ON \
-DHPX_WITH_EXAMPLES=ON \
-DHPX_WITH_APEX=TRUE \
-DHPX_WITH_APEX_TAG=develop \
-DHPX_WITH_APEX_NO_UPDATE=FALSE \
-DAPEX_WITH_ACTIVEHARMONY=FALSE \
-DAPEX_WITH_OTF2=TRUE \
-DOTF2_ROOT=${otf2} \
-DAPEX_WITH_PAPI=FALSE \
..

make -j8 -l8 core tests.examples.quickstart
ctest -V -R tests.examples.quickstart
```

This example will show how to build APEX (including all of its dependencies for this example) and run the example.

APEX has support for the OpenMP Tools interface (OMPT), proposed as part of the OpenMP 5.0 specification (under review as of January 2017). Using the OMPT interface, APEX gets a callback every time that registered events are encountered in a supported OpenMP runtime. APEX includes a prototype OMPT implementation, based on the Intel OpenMP runtime that was open-sourced in April of 2013. This runtime provides support for Intel, GCC and Clang compiler OpenMP API calls.

APEX also uses Active Harmony and Binutils support in this example. Like OMPT, they are automatically downloaded, configured and built to work with APEX.

This example also uses the [gperftools](http://gperftools.googlecode.com) library provided by Google. This provides the tcmalloc library, a drop-in replacement for system malloc that is much faster in multithreaded applications. Similar libraries are [Intel TBB](https://www.threadingbuildingblocks.org/tutorial-intel-tbb-scalable-memory-allocator) or [jemalloc](https://github.com/jemalloc/jemalloc).  APEX currently supports tcmalloc and jemalloc, TBB is planned for the future.

# Step 1: Download APEX (to get latest code)
```
git clone https://github.com/khuck/xpress-apex
cd xpress-apex
```

# Step 2: Configure APEX
```
mkdir build
cd build
cmake \
-DCMAKE_BUILD_TYPE=RelWithDebInfo \
-DBUILD_TESTS=TRUE \
-DBUILD_EXAMPLES=TRUE \
-DBUILD_ACTIVEHARMONY=TRUE \
-DBUILD_BFD=TRUE \
-DBUILD_OMPT=TRUE \
-DGPERFTOOLS_ROOT=/usr/local/gperftools/2.5 \
-DUSE_PLUGINS=TRUE \
-DCMAKE_INSTALL_PREFIX=../install ..
```
If you don't have gperftools, omit the "GPERFTOOLS_ROOT" argument to cmake.

# Step 3: Build APEX
```
make -j16
make install
```
As mentioned in the introductory paragraph, this will download, configure, build and install each of Active Harmony, OpenMP runtime with OMPT support and Binutils.  Then the APEX code will be built and installed.

# Step 4: Run the example


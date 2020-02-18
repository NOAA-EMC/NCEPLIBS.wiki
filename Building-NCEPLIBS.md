## 1. Required Software

Building NCEPLIBS requires a Fortran compiler, a C compiler, MPI, a modern CMake, NetCDF, ESMF, and Jasper. These external libraries can be obtained externally or [using NCEPLIBS-external](https://github.com/NOAA-EMC/NCEPLIBS-external) which conveniently packages all the required third-party libraries into a single build. 

The instructions on the [NCEPLIBS-external Wiki](https://github.com/NOAA-EMC/NCEPLIBS-external/Wiki) describe in detail the requirements and provide setup instructions for supported platforms. It is also possible to skip installing certain components and set the appropriate environment variables so that the NCEPLIBS build system finds them. This is also discussed in detail on the NCEPLIBS-external Wiki.

## 2. Get the Code

First, clone the repository:

`git clone https://github.com/NOAA-EMC/NCEPLIBS`

Then, switch to the release branch:

` cd NCEPLIBS`

`git checkout release/public-v1`

Since this project uses submodules they must be initialized by running:

`git submodule update --init --recursive`


## 3. Build

CMake uses an out-of-source build, so create a directory for the build:

`mkdir build`

`cd build`

Set the compilers, if needed, to match those being used for compiling NCEPLIBS-external and the UFS applications later: `FC`, `CC`, and `CXX` environment variables can be used to point to the desired Fortran, C, and C++ compilers.

Then, run CMake from inside your build directory and pass it the location of the NCEPLIBS-external install directory (if using).

`cmake .. -DEXTERNAL_LIBS_DIR=<path-to-external-libs-install>`

For libraries that are installed by NCEPLIBS-external, no additional settings are required for building the NCEPLIBS other than the `-DEXTERNAL_LIBS_DIR ` flag (but see the note on static builds below). For libraries that were installed separately from NCEPLIBS-external, it may be necessary to set the appropriate environment variables so that `cmake` is able to find them. Please refer to the [NCEPLIBS-external Wiki](https://github.com/NOAA-EMC/NCEPLIBS-external/Wiki) for details.

The default install location is `<build_dir>/install`, but it can be modified by adding:

`-DCMAKE_INSTALL_PREFIX=<path>` when running CMake

When static linking is the default option on a given system (e.g. Cray), add
```
-DSTATIC_IS_DEFAULT=ON
```
to the `cmake` call.

Then, finally run:

```
make -j<x>
make install
```

This will make and install all the NCEPLIBS and place them into the install directory.


## 4. Setting your environment to build the UFS Weather Model 

NCEPLIBS produces a shell script that can be sourced to setup your environment to build the UFS Weather Model. Located in `<install>/bin` are `setenv_nceplibs.sh` and `setenv_nceplibs.csh`. Sourcing them will set environment variables that tell the model where to find various libraries such as NCEPLIBS and NetCDF.

`source <install>/bin/setenv_nceplibs.sh` 
(or csh if running C shell)


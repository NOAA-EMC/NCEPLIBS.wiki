# Welcome to the NCEPLIBS wiki!

## Introduction

NCEPLIBS contains the libraries required to build the UFS Weather Model. There are two categories of libraries that are needed:
1. Bundled or NCEP libraries. These are libraries developed for use with the UFS Weather Model. Most have a NCEPLIBS prefix in the repository, e.g. NCEPLIBS-bacio. UFS-UTILS is also included in this category.
2. External or third-party libraries. These are libraries that were developed external to the UFS Weather Model. They are more general software packages that are also used by other models. Building these is optional, and NCEPLIBS can be configured to point to existing builds of these libraries.

This documentation and the library build are work in progress and currently undergoing rapid development. Do not expect any of this to work.

## Documentation and User Support

The documentation for NCEPLIBS is on this wiki - there is not currently a User's Guide. The wiki for the associated NCEPLIBS-external repository has documentation on building the external library dependencies.

## Requirements

Building NCEPLIBS requires a Fortran compiler, a C compiler, MPI, and CMake. Existing installations of the libraries provided by this package that are marked as optional below can be used.

CMake is generally pretty good at figuring out which compilers to use, but they can also be set manually by setting the
`FC`, `CC`, and `CXX` environment variables to point to the desired Fortran, C, and C++ compilers.

## Included Libraries

The NCEPLIBS umbrella build contains the following libraries:

**Thirdparty libraries, optional**
```
curl
hdf5
jasper
libpng
netcdf
netcdf-fortran
zlib
esmf
```
**NCEP libraries**
```
NCEPLIBS-bacio
NCEPLIBS-bufr
NCEPLIBS-crtm
NCEPLIBS-g2
NCEPLIBS-g2tmpl
NCEPLIBS-gfsio
NCEPLIBS-grib_util
NCEPLIBS-ip
NCEPLIBS-landsfcutil
NCEPLIBS-nemsio
NCEPLIBS-nemsiogfs
NCEPLIBS-post
NCEPLIBS-prod_util
NCEPLIBS-sfcio
NCEPLIBS-sigio
NCEPLIBS-sp
NCEPLIBS-w3emc
NCEPLIBS-w3nco
UFS_UTILS (chgres_cube)
```
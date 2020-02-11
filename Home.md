# Welcome to the NCEPLIBS wiki!

This wiki includes an overview describing how the software in NCEPLIBS and an associated repository, NCEPLIBS-external, together satisfy the library dependencies for the [UFS Weather Model](https://github.com/ufs-community/ufs-weather-model/wiki).

There is also information on this wiki specific to NCEPLIBS. For that, see [Building NCEPLIBS](https://github.com/NOAA-EMC/NCEPLIBS/wiki/Building-NCEPLIBS) on the navigation bar at right. 

**This repository and wiki is not yet ready for general community use.**

## Overview of NCEPLIBS and NCEPLIBS-external ##

NCEPLIBS (this repo) and [NCEPLIBS-external](https://github.com/NOAA-EMC/NCEPLIBS-external/wiki) contain all the libraries required to build the [UFS Weather Model](https://github.com/ufs-community/ufs-weather-model/wiki). The repositories also include scripts that will help you build those libraries. 

There are two categories of libraries that are needed:
1. Bundled libraries (NCEPLIBS). These are libraries developed for use with the UFS Weather Model. Most have a NCEPLIBS prefix in the repository, e.g. NCEPLIBS-bacio. UFS-UTILS is also included in this category. [See the list of required bundled libraries.](https://github.com/NOAA-EMC/NCEPLIBS/wiki/Bundled-Libraries)
2. Third-party libraries (NCEPLIBS-external). These are libraries that were developed external to the UFS Weather Model. They are general software packages that are also used by other models in the community. Building these is optional, since existing builds of these libraries can be pointed to instead. [See the list of required third-party libraries.](https://github.com/NOAA-EMC/NCEPLIBS/wiki/Third-Party-Libraries)

## Pre-configured and Supported Platforms

Pre-configured platforms are those where NCEPLIBS and NCEPLIBS-external are both already installed. Currently, these platforms are Cheyenne, Stampede2, Hera, and WCOSS. TODO: THIS LIST SHOULD BE IN ONLY ONE PLACE. 

Supported platforms are those where NCEPLIBS and NCEPLIBS-external are expected to work. These are macOS and Linux using the open-source GNU compilers (or a combination of the LLVM clang and GNU gfortran compiler for macOS), and the Intel compilers. 

## Documentation and User Support

The documentation for NCEPLIBS is on this wiki - there is not currently a User's Guide. Documentation on building third-party libraries is on the [NCEPLIBS-external wiki](https://github.com/NOAA-EMC/NCEPLIBS-external/wiki).

You can also get help through a user support forum set up specifically for issues related to build dependencies.

| Get expert help through the Build Dependencies Support Forum.<br>(Link coming soon!) | <a href="http://ufscommunity.org"><img width="185" alt="image_2002_build_support_forum" src="https://user-images.githubusercontent.com/3519281/74211740-7dcd7b80-4c4e-11ea-910f-819024da4756.png"></a> |
| :--- | :--- |


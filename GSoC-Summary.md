##GSoC Summary

As the GSoC progressed, my project turned out to be a bit different than what I set out to do at the beginning. To summarize what I did,

###CMake Package
SymEngine is using CMake as its build tool and to build SymEngine in Sage environment, CMake needed to be built first in Sage. Ticket at Sage to build CMake is at http://trac.sagemath.org/18078. Main issue was that CMake, although supports a number of compilers, building CMake itself is supported by only a few compilers, in the case of OS X only Clang. Sage was using its own gcc to compile C/C++ projects. Details about patches needed are here, http://isuruf.blogspot.com/2015/06/gsoc-2015-week-4.html. 

Now you can just do `./sage -i cmake` to install the CMake package in Sage.



Add floating point support for SymEngine, #431, #432, #439, #446, #448, #456, #459, #465, #466, #467, #504, #561, #565 which included, RealDouble, ComplexDouble, RealMPFR and ComplexMPC classes.

Wrapping more functionality into Python, #433, #525, #526, #534, #538 which included wrapping hyperbolic functions, adding more methods like `__getitem__` for Matrices and making the wrappers usable from other Cython modules.

Patches to build and test in OS X and Windows, #473, #547, #552, #553, #560 and #564 where patches for support for OS X and Windows including MSVC, MinGW and MinGW-w64 were introduced.


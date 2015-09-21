GSoC Summary

As the GSoC progressed, my project turned out to be a bit different than what I set out to do at the beginning. To summarize what I did,

CM

Add floating point support for SymEngine, #431, #432, #439, #446, #448, #456, #459, #465, #466, #467, #504, #561, #565 which included, RealDouble, ComplexDouble, RealMPFR and ComplexMPC classes.

Wrapping more functionality into Python, #433, #525, #526, #534, #538 which included wrapping hyperbolic functions, adding more methods like `__getitem__` for Matrices and making the wrappers usable from other Cython modules.

Patches to build and test in OS X and Windows, #473, #547, #552, #553, #560 and #564 where patches for support for OS X and Windows including MSVC, MinGW and MinGW-w64 were introduced.


# C++ speed up floating point calcuation

    #if defined(__SSE3__)
    #include <pmmintrin.h>
    #endif


    //#if defined(__SSE3__)
    #if defined(__AVX__)
    	_MM_SET_FLUSH_ZERO_MODE(_MM_FLUSH_ZERO_ON);
	//_MM_SET_FLUSH_ZERO_MODE(_MM_FLUSH_ZERO_OFF);
	_MM_SET_DENORMALS_ZERO_MODE(_MM_DENORMALS_ZERO_ON);
	//_MM_SET_DENORMALS_ZERO_MODE(_MM_DENORMALS_ZERO_OFF);
    #endif

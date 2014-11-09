## ViennaCL 1.6.x, x > 0

### Planned features
* Stabilize existing (experimental or OpenCL-only) functionality (AMG, SPAI, FFT, etc.)
* Rearrange test suite to reduce overall compilation times
* Get rid of Boost as much as possible/reasonable
* Bugfixes as needed

According to our versioning policy, updates to the 1.6.x branch will not change the public API, only fix bugs and improve performance.

## ViennaCL 1.7.x

### Planned features
* No internal use of Boost.uBLAS
* Full GPU-based AMG preconditioner, faster CPU-assisted AMG preconditioners
* Better support for reductions (vector-reduction, row-wise reduction, col-wise reduction). Naive OpenMP/CUDA implementation, but integrated in the kernel generator for OpenCL.
* Full integration of the micro-scheduler and the generator
* Better support for hybrid architectures (AMD APUs, etc.). More hardware of that kind will hit the market...
* Fast dense solver (LU factorization) with pivoting
* Better auto-tuned profile (ie we want a profile that minimizes the expected loss of performance over all the possible input, rather than just a profile tuned for big structures)
* Target more recent hardware (Maxwell, CPUs, and possibly get synchronized with AMD to have preliminary support for the Rx 300 series)

## ViennaCL 1.8.x and beyond

It is not yet clear whether there will be a 1.8.x release at all. Will be reevaluated after the 1.7.0 release.

### Planned features
* Hook in external BLAS libraries and use them as a computing backend
* Complex arithmetics
* More algorithms for eigenvalue computations



## ViennaCL 2.0.0

A couple of interface changes are necessary for ViennaCL 2.0.0 to allow for high performance and flexibility. The following items are in discussion:

### Shared C library

The current header-only approach in C++ has already been stretched beyond its limits. Most importantly, it prohibits adoption by other languages and results in significant compilation times. A shared C library with minor object-oriented features with tutorials on how to e.g. call from FORTRAN will open ViennaCL up to a new (large) user base.

### Alignment

Making the alignment of vectors/matrices in ViennaCL 1.x.y a template parameter was a design error, as the optimal padding is not known until runtime (device-specific). For matrices it is even necessary to distinguish row- and column-padding.

### Make the ScalarT a runtime parameter?

C++ templates become pretty heavy for the compiler. Also, some implementations could be made more compact if the arithmetic type is not fixed at compile time. Will reduce compilation times quite substantially.

### Distributed vectors and matrices (multiple devices, possibly mixed CUDA/OpenCL/OpenMP).

Presumably no MPI, but using shared memory directly. There is a lot of software out there providing MPI across compute nodes, but they struggle with many processes per node. If we can fully exploit a single node, this would help these other packages a lot.


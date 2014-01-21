## ViennaCL 1.5.x, x > 0

### Further polishing
* Extend interaction of kernel generator and scheduler
* More device-specific kernels for better performance
* Reduce compilation times (host and OpenCL, the latter via a better granularity)
* Stabilize existing (experimental or OpenCL-only) functionality (AMG, SPAI, FFT, etc.)
* Improve and extend documentation (Doxygen 1.8)
* Improve performance on MIC
* Get rid of Boost as much as possible/reasonable

According to our versioning policy, updates to the 1.5.x branch will not change the public API, only fix bugs and improve performance.

## ViennaCL 1.6.x

### Planned features
* Hook in external BLAS libraries and use them as a computing backend
* Stabilize existing (experimental or OpenCL-only) functionality (AMG, SPAI, FFT, etc.)
* Fast dense solver (LU factorization) with pivoting
* Distributed vectors and matrices (multiple devices, possibly mixed CUDA/OpenCL/OpenMP). Presumably no MPI, but using shared memory directly). There is a lot of software out there providing MPI across compute nodes, but they struggle with many processes per node. If we can fully exploit a single node, this would help these other packages a lot.
* Support for reductions (vector-reduction, row-wise reduction, col-wise reduction). Naive OpenMP/CUDA implementation, but integrated in the kernel generator for OpenCL.
* Full integration of the micro-scheduler and the generator
* Get rid of Boost as much as possible/reasonable

## ViennaCL 1.7.x and beyond

### Planned features
* Better support for hybrid architectures (AMD APUs, etc.). More hardware of that kind will hit the market...
* Complex arithmetics
* More algorithms for eigenvalue computations
* Fast dense solver (LU factorization) with pivoting


## ViennaCL 2.0.0

A couple of interface changes are necessary for ViennaCL 2.0.0 to allow for high performance and flexibility. The following items are in discussion:

### Alignment

Making the alignment of vectors/matrices in ViennaCL 1.x.y a template parameter was a design error, as the optimal padding is not known until runtime (device-specific). For matrices it is even necessary to distinguish row- and column-padding.

### Make the ScalarT a runtime parameter?

C++ templates become pretty heavy for the compiler. Also, some implementations could be made more compact if the arithmetic type is not fixed at compile time. Will reduce compilation times quite substantially.



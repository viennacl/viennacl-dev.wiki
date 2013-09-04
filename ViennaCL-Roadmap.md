## ViennaCL 1.5.x

### New Features
* Integer types: vector<int>, matrix<int>, etc.
* Scheduler: Allows for fusing operations from multiple code lines into single kernels. Also resolves restrictions from template metaprogramming. Disabled by default.
* Better support for multithreading (via viennacl::context as a generic layer over OpenMP/CUDA/OpenCL)
* New kernel generator, linked in via scheduler
* Low-level C interface ('BLAS library')
* Multiple inner products with common right vector: Enables improvements for e.g. GMRES
* Asynchronous copy for vectors
* Sparse-times-Dense matrix multiplication
* Element-wise operations for matrices
* Host and CUDA buffers can now also be supplied to matrices and vectors and used for computations

According to our versioning policy, updates to the 1.5.x branch will not change the public API, only fix bugs and improve performance.

## ViennaCL 1.6.x and beyond

### Planned features
* Better support for hybrid architectures (AMD APUs, etc.). More hardware of that kind will hit the market...
* Complex arithmetics
* More algorithms for eigenvalue computations
* Stabilize existing (experimental or OpenCL-only) functionality (AMG, SPAI, FFT, etc.)
* Fast dense solver (LU factorization) with pivoting
* Distributed vectors and matrices (multiple devices, possibly mixed CUDA/OpenCL/OpenMP). Presumably no MPI, but using shared memory directly). There is lots of software out there providing MPI across compute nodes, but they struggle with many processes per node. If we can fully exploit a single node, this would help these other packages a lot.
* Support for reductions (vector-reduction, row-wise reduction, col-wise reduction). Naive OpenMP/CUDA implementation, but integrated in the kernel generator for OpenCL.

## ViennaCL 2.0.0

A couple of interface changes are necessary for ViennaCL 2.0.0 to allow for high performance and flexibility. The following items are in discussion:

### Alignment

Making the alignment of vectors/matrices in ViennaCL 1.x.y a template parameter was a design error, as the optimal padding is not known until runtime (device-specific). For matrices it is even necessary to distinguish row- and column-padding.

### Make the ScalarT a runtime parameter?

C++ templates become pretty heavy for the compiler. Also, some implementations could be made more compact if the arithmetic type is not fixed at compile time. Will reduce compilation times quite substantially.



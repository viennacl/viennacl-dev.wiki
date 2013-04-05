In order to come up with portable performance across the different devices out there we need to keep the various architectural differences in mind. Things to do and keep in mind:

* **Check performance of vector operations**: How to do blocking to get best bandwidth? Experiments indicate that the best choice on CPUs is 1 thread per work group, and the number of work groups is the same as the number of cores. On the GPU, float4/double4 gives much better performance on AMD devices. Intel MIC is still to be explored better. Checks:
    - Does the best configuration change notably with size
    - Differences AMD SDK vs. NVIDIA SDK vs. INTEL SDK?

( to be continued )
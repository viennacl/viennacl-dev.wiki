A couple of interface changes are necessary for ViennaCL 2.0.0 to allow for high performance:

## Alignment

Making the alignment of vectors/matrices in ViennaCL 1.x.y a template parameter is too restrictive, as the optimal padding is not known until runtime (device-specific). For matrices it is even necessary to distinguish row- and column-padding.

( to be continued )

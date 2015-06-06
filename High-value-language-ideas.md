The current high value language ideas are the following, largely in the order they should be implemented but there are various dependencies.

## Type aliases

Introduce type aliases: ```@flatjs type X = int32.atomic.Array```,  then ```X.set()``` and ```X.get()```.  This will reduce clutter significantly.

## Extracting TypedArrays from flatjs arrays

We want a facility so that given a flatjs array of primitives (we could also allow atomics, but it ends there), we can extract a typed array (SharedTypedArray or TypedArray, depending on what the underlying memory is) that maps the flatjs array.  The reasons to do this are performance (one object handle), safetyp (range checking), and simplicity (more natural syntax).

Likely high value ideas are:

* Getting rid of the "no pointers to structs" rule, clean up the notion of reference.  Structs become
  classes that are inlined in the parent object, without a vtable.
* Allow structs and primitives to be allocated on the heap with ```@new```
* Allow structs to carry non-virtual methods
* Clean up the type notation uniformly, so that we have ``int32.Array``, this leads directly to
  support for arrays of atomics (``int32.atomic.Array``) and nested arrays (```T.Array(n).Array```)
  and perhaps even array fields (```fld : T.Array(10)```)

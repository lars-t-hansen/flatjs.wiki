The current high value ideas are:

* Getting rid of the "no pointers to structs" rule, clean up the notion of reference.  Structs become
  classes that are inlined in the parent object, without a vtable.
* Allow structs and primitives to be allocated on the heap with ```@new```
* Require virtual methods to be defined with ```@virtual```, implement the distinction.  Remove the
  special case for the ```init``` function.
* Allow structs to carry non-virtual methods with ```@method```.  Poster child: a ```Lock``` structure
  with methods called ```acquire()``` and ```release()```.
* Clean up the type notation uniformly, so that we have ``int32.Array``, this leads directly to
  support for arrays of atomics (``int32.atomic.Array``) and nested arrays (```T.Array(n).Array```)
  and perhaps even array fields (```fld : T.Array(10)```).  Look to TypedObjects,
  http://wiki.ecmascript.org/doku.php?id=harmony:typed_objects.
* Generalize the syntax by moving from underscore to dot notation, and suffixing the operation, with
  load implicit and store implicit if followed by the assignment operator.  That is, we write
  ```
     SELF.spaceAvailable.expectUpdate(probe, remaining)
  ```
  not, as now,
  ```
     SELF.expectUpdate_spaceAvailable(probe, remaining);
  ```
* Introduce type aliases: ```@flatjs type X = int32.atomic.Array```,
  then ```X.set()``` and ```X.get()```.  This will help reduce clutter.

The current high value language ideas are the following, largely in the order they should be implemented but there are various dependencies.

## Distinguish virtuals and non-virtuals

Require virtual methods to be defined with ```@virtual```, not ```@method```, which will be reserved for non-virtual methods (incompatible change).

Remove the special case for the ```init()``` function, it will normally be defined with ```@method``` and needs no special support.

## Clean up what a struct is

Get rid of the impotent "no pointers to structs" rule, and clean up the notion of reference: we should be able to create a reference to anything, even to primitive fields and pointer fields and array elements of any type in any array.

Allow structs to carry non-virtual methods with ```@method```.  The poster child for this is a ```Lock``` structure with methods called ```acquire()``` and ```release()```, to be reused inside other objects.

Allow structs and primitives to be allocated on the heap with ```@new```.

Structs are now distinguished from classes in three ways:

* inlined in a parent object / have a value-like nature (this is essential)
* no inheritance (this is arbitrary and should probably be fixed)
* no virtual methods (this is obvious, given there's no inheritance, but if there were inheritance
  I'd still insist on this to ensure that structs are POD)

However this sort of runs into problems with ```@set``` which you'd expect to take a reference but which can't, really - no way to tell it apart.  Maybe a ```@setRef``` method is the thing.

(An alternative is to remove references altogether and just pay (occasionally?) for the copy-out cost.  Now we will have appropriate value types.  But I doubt that's quite right.  Or we could follow Pascal and C++ and not distinguish between classes and structs per se but between fields that are pointers and those that are not.  This creates complications and might require a more static language to be safe to use.  I don't want to do this if I don't have to.)

## Clean up the notation

Clean up the type notation uniformly, so that we have ``int32.Array``, this leads directly to
support for arrays of atomics (``int32.atomic.Array``) and nested arrays (```T.Array(n).Array```)
and perhaps even array fields (```fld : T.Array(10)```).  Look to TypedObjects,
<http://wiki.ecmascript.org/doku.php?id=harmony:typed_objects>.

Generalize the syntax by moving from underscore to dot notation, and suffixing the operation, with
load implicit and store implicit if followed by the assignment operator.  That is, we write
```
     SELF.spaceAvailable.expectUpdate(probe, remaining)
```
not, as now,
```
     SELF.expectUpdate_spaceAvailable(probe, remaining);
```

Finally, make ```_``` and ```$``` available in identifiers - to serve as a poor man's "private" signifier, if nothing else.  (Ideally, make all Unicode letters available.)

## Type aliases

Introduce type aliases: ```@flatjs type X = int32.atomic.Array```,  then ```X.set()``` and ```X.get()```.  This will reduce clutter significantly.

## Extracting TypedArrays from flatjs arrays

We want a facility so that given a flatjs array of primitives (we could also allow atomics, but it ends there), we can extract a typed array (SharedTypedArray or TypedArray, depending on what the underlying memory is) that maps the flatjs array.  The reasons to do this are performance (one object handle), safetyp (range checking), and simplicity (more natural syntax).

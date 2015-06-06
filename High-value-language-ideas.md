The current high value language ideas are the following, largely in the order they should be implemented but there are various dependencies.

## FlatJS types should be JS types, too

The type object for struct S should be a JavaScript constructor called S which when invoked with ```new``` returns an empty object (possibly with sane default values for the fields of S, but that's at most an optimization).

Similarly the type object for class C, and in addition, if C derives from B then we'd like C's prototype object to be a B.  (This introduces an ordering dependency I was hoping to avoid, but basically, it means that when the class object for C is created, the class object for B must already exist.)

The purpose here is to set things up for automating front objects and to get rid of getters and setters in FlatJS structs.

When a struct is read as a unit, we want the resulting object automatically to be an instance of the class object with a field for each property containing a similarly read value.  With this change there's really not much reason at all to hang onto getters and setters, perhaps they can be optional (for when special types must be constructed - seems useful).

There should be an operation on the type object for FlatJS class C called "view" (maybe, or "fromPointer" maybe) that takes a shared-memory pointer to a C instance and returns a new C front object instance.  It can even error check.  That instance should have a getter called "pointer" (maybe) or "toPointer" (maybe) that gets that pointer out of the front object.

The front object should have getters and setters for direct properties, and trampolines for the methods, of the underlying shared class.  (Note, though, that that does not necessarily make sense with methods on structs, since those are copied into JS memory.  Consider Lock as an example.  Perhaps this leads to a situation where some structs are not copyable ("we have a directive for that"), which further blurs the notion of what a struct is.)

The purpose here is not high performance, but the ability of shared objects to fit somewhat better into JS programs.  (Of course, without finalization there can be no useful shared storage management, but what can you do.)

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

## Type aliases

Introduce type aliases: ```@flatjs type X = int32.atomic.Array```,  then ```X.set()``` and ```X.get()```.  This will reduce clutter significantly.

## Extracting TypedArrays from flatjs arrays

We want a facility so that given a flatjs array of primitives (we could also allow atomics, but it ends there), we can extract a typed array (SharedTypedArray or TypedArray, depending on what the underlying memory is) that maps the flatjs array.  The reasons to do this are performance (one object handle), safetyp (range checking), and simplicity (more natural syntax).

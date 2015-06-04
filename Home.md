## Language ideas to investigate

### Likely medium value


* The use of an ```init()``` function is very 1980s' - indeed the pattern
  comes from Modula-3.  A standard Java/C++ style constructor is
  probably better.  That also requires a provision for ```super()``` within
  the constructor.  Of course @new should invoke the constructor
  automatically, and the constructor needs to invoke the constructors
  of members.  Structs should allow for constructors.  When allocating
  an array of structs, struct constructors should be called.  Such a
  change is compatible with the current system (trivial constructors
  all the way).
* A destructor will be useful, since memory management is manual.
  A destructor would call member destructors and base destructors.
  Presumably there would be some @delete operator?  (Though see
  below, re syntax)
* The ```@flatjs``` syntax conflicts with, or at least can be confused with,
  ES7/TS1.6 decorator syntax.  It may be the other uses of ```@``` are also,
  or even more, problematic, if only because we'd want to be kind to
  decorators that are embedded within flatjs code.  Useful to fix this.
* More SIMD types, as they become available.  See:
  http://littledan.github.io/simd.html,
  https://github.com/johnmccutchan/ecmascript_simd
* Structs should be allowed to inherit from other structs
* Private properties would be helpful: ```private x : int32```
* Private methods ditto.
* Final classes would be helpful (devirtualization, privacy)
* Remove (somehow) the restriction on the use of ```_```.  This may
  not be too hard in practice, mostly a question of flagging
  ambiguities to force the use of other names when it becomes
  a problem.

### Unclear value / to be resolved

* In some of the SIMD work there's mention of Float32x4Array and
  operations on that, although there's nothing in the SIMD spec and
  nothing in Firefox.  Right now, float32x4.array is just a float32
  array, which will be a compatibility issue(?) if the new view
  type is ever added.
* The one-argument ```@set``` and the no-argument ```@get``` are most easily
  generated from the field-wise getters and setters, so maybe
  the syntax is ```@get``` generate and ```@set``` generate, to make them happen
  with default behavior?
* Is there really a need to use ```@new``` instead of just ```new```?
* There's really no reason to stick with ```@new``` and ```@delete```, the
  syntax could be ```ClassName.create(arg, ...)``` and
  ```ClassName.destroy(p, arg, ...)```.  For arrays, it would be
  ```TypeName.array.create(arg, n)``` and
  ```TypeName.array.destroy(p, arg, n)```.
* Allow the use of ```$``` in identifiers, so that it's possible to
  create a poor man's private properties, since ```_``` is illegal.
  Note hash algorithm may have to change.
* Class constructor and static properties.  Really quite unclear how
  to handle this, since there is no shared-memory representation of
  the class at present.  Clearly it's possible for the runtime to
  create such a representation lazily, and to invoke the class
  constructor the first time etc.  A static property would then
  live in such a shared class object.
* Static methods only make sense once we have private fields and
  private methods, I think.
* Array elements cannot be atomic/synchronic primitives for reasons of
  type system syntax (mostly); this is a regrettable restriction.
  we'd want eg ```atomic_int32.array_add(v, x)```, which is pretty clunky
  but would work.
* Once you have a macro processor that replaces instances of
  TypeName.propname with anything else, it's a short slide down the
  slippery slope to add enums and compile-time constants (which would
  be necessary for in-line arrays with symbolically defined lengths,
  ```@flatjs const x = 10```.
* Sliding further, constant expressions.
* String types, maybe?  Easy enough to define a SharedString class
  that references an underlying array, probably.  Doing so would get
  into interesting territory about sharing and refcounting and
  assignment, maybe.
* Instead of ```T.ref_fld(self)``` we could operate with ```T.offset_fld``` as a
  constant, if it matters
* Each type object could contain a map of its names to offsets within
  the struct

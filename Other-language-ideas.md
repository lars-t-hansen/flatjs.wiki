Discussion of language features of unknown value or utility.

## Elaborated ideas - desired

### Multi-dimensional arrays

Consider:
```
@flatjs type Grid = int32.Array(*,10)
var v = @new Grid(5)  // 5 rows, 10 columns
var q = Grid.at(v, 3, 7)
Grid.setAt(v, 1, 9, x)
```
or even
```
@flatjs type Grid = int32.Array(*,*)
var v = @new Grid(5,8) // 5 rows, 8 columns
```
In 1D array types, ```(*)``` is implicit, and this is just generalized for higher dimensions.

In this situation, an array must carry size information.  It probably needs to do that anyway.  If the type can carry the size of the inner dimensions then constants should be generated into accessor code.

### Elaborated ideas - inconclusive

### In-line arrays

In classes and structures it should be possible to declare arrays that are inline fields.  For example,
```
@flatjs class C {
    xs: int32.Array(10)
} @end
```
In this scenario, a bare reference to C.xs should probably be rejected (for now); use ```C.xs.ref(p)``` to get a reference to the array field.  ```C.xs.at(p,n)``` reads an element.

### Static methods

Static methods can currently be implemented by just storing methods (with unique names) into the class object, or for that matter, just having global functions - all information is public anyway.  Once we have private fields and methods in the classes that might change, and obviously if we get some kind of class constructor / class static property idea.

### Arrays of arrays

"Arrays of arrays" are of questionable value.  It is probably desirable to generalize array creation syntax so that we can say ```@new T.Array.Array(10)``` to allocate an array of 10 pointers whose types are technically ```T.Array```, but it's not obvious that accessor syntax should follow, unless we start implementing a lot more dynamic type checking.

Type aliasing syntax might change that calculus, since if I can define
```
@flatjs type Grid = T.Array.Array;
var v = @new Grid(10);
p = Grid.at(v, 3)
```
then it is desirable to generalize the syntax to make sense of the above.  But enforcing it is tricky.

### Constructor and destructor

The use of an ```init()``` function is very 1980s' - indeed the pattern comes from Modula-3.  A standard Java/C++ style constructor is probably better, introduced by ```@constructor```.  Structs should also allow for constructors.  The ```@new``` operator invokes the constructor (and for each element, in an array of structs).

However, there are several complications.  There must be a provision for a ```super()``` call within the constructor, to construct any base class.  And if a member has a constructor that is not nullary then there must be a way to specify how that member is constructed.

Similarly a destructor will be useful, since memory management is manual.   A destructor would call member destructors and base destructors.  Presumably there would a ```@delete``` operator.

### Structure inheritance

On the one hand this is unproblematic: there are no virtual methods, fields may not overlap.  On the other hand, is there enough utility?  Not clear that there is.

### Move virtual methods to front objects

Virtual methods are currently implemented as static methods that do a class-ID based dispatch to the proper implementation method.  Suppose instead that a lookup of the class-ID in a table results in the type object for the object, and that we then call the method on that object.  Since the prototype relationship of the type objects corresponds to the type relationship of the cflat objects, method override has its normal form (first method found in a prototype chain is the one that's invoked).

For virtuals that have to distinguish many cases such lookup might well be faster, but the purpose is really to move method calls back into the JS realm, where methods are patchable and behave normally.

## Grab bag of ideas not yet worked out

* The ```@flatjs``` syntax conflicts with, or at least can be confused with,
  ES7/TS1.6 decorator syntax.  It may be the other uses of ```@``` are also,
  or even more, problematic, if only because we'd want to be kind to
  decorators that are embedded within flatjs code.  Useful to fix this.
* More SIMD types, as they become available.  See:
  http://littledan.github.io/simd.html,
  https://github.com/johnmccutchan/ecmascript_simd
* Private properties would be helpful: ```private x : int32```
* Private methods ditto.
* Final classes would be helpful (devirtualization, privacy)
* In some of the SIMD work there's mention of Float32x4Array and
  operations on that, although there's nothing in the SIMD spec and
  nothing in Firefox.  Right now, float32x4.array is just a float32
  array, which will be a compatibility issue(?) if the new view
  type is ever added.
* Should it be possible to disable getters and setters with a directive?  Consider "Lock", which cannot meaningfully be copied out as a value.
* There's really no reason to stick with ```@new``` and ```@delete```, the
  syntax could be ```ClassName.create(arg, ...)``` and
  ```ClassName.destroy(p, arg, ...)```.  For arrays, it would be
  ```TypeName.array.create(arg, n)``` and
  ```TypeName.array.destroy(p, arg, n)```.
* Class constructor and static properties.  Really quite unclear how
  to handle this, since there is no shared-memory representation of
  the class at present.  Clearly it's possible for the runtime to
  create such a representation lazily, and to invoke the class
  constructor the first time etc.  A static property would then
  live in such a shared class object.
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

## Completely blue sky

### On-line compilation

Is there any way that the compiler can just be dropped into a web page and can act on (selected) loaded scripts?  The problem is mainly with the macro substitution, since that requires rewriting text.  Should experiment with generating functions instead - for those functions that are actually used.  If the performance is OK then why not.  But that does not help with SELF macros.

### Multiple heaps

Clearly it would be desirable for library building to be able to have multiple heaps - it makes libraries composable without needing a lot of coordination for initial heap sizing.

There are several things that stand in the way of that.  One is mutable fields in the FlatJS object and global variables for the memory arrays.  (Really the same thing - global state.)

The only variable in FlatJS is the type map, it seems easy to fix that with some kind of compiler option that says which "namespace" the type belongs to, and then we use a variable keyed on the namespace name.

But fixing the memory arrays means baking the memory arrays into each type object, probably, or at least binding them to the methods somehow (probably not good enough - consider global functions).  That baking-in may lead to a slowdown, don't know how bad it'll be.

Another problem then comes up, namely, that programs in disjoint heaps can't share types.

Maybe the type objects can be namespaced too.  More complication.

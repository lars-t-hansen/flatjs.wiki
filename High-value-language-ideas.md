These are probable high-value language ideas that are not yet ready to be filed as issues.

## Type aliases

Introduce type aliases.  Consider eg, ```@flatjs type X = int32.atomic.Array```,  then ```X.setAt(p,x,v)``` and ```X.at(p,x)```.  This will reduce clutter for when we can't help using canonical accessor syntax.

## Variable annotations

The syntax for field/element reference etc is pretty clunky, with every usage requiring the type name to be restated.  Type aliases can help, but another possibility is variable annotation - like SELF macros in methods, it reduces clutter within the scope of the annotation.  (SELF is effectively a variable that is annotated by the type of the class that the method is in.)

One possibility: ```@var x : T = init``` translates as ```var x = init``` (with init defaulting to 0) and within the scope of x, x is known to have type T.  Ditto ```@let``` and ```@const```.  In that scope, then, we can write x.y instead of T.y(x), x.y = v instead of T.y.set(x,v), and so on.

Of course this puts a strain on the flatjs compiler, if it now has to track scopes too.  To simplify that, we can allow ```@var``` only at the top level, and require ```@let``` within all blocks.  Or we can say that ```@var``` is more restricted in its effect: the declaration is in effect from the point of definition to the end of the surrounding block.  (I like that.)  Effectively, it is a var but expansion treats it like let.

In TypeScript, the variable would be annotated with "number".  (Indeed, when translating TypeScript the SELF variable should be annotated with "number" too.)

This also allows a shorthand for arrays which we don't have now:
```
@let objs : int32.Array
v = objs.at(10)
objs.setAt(10,v)
```

It would also be useful to allow these annotations on formal parameters, but the syntax is tricky.  Perhaps allow the '@' to be applied to the type, or use '@:' as the annotation syntax.  So:
```
let objs @: int32.Array
...
function f(y@:Surface) { ... }
```
or perhaps make ```@``` available as a keyword within the parameter list, by itself or with let, like this:
```
function f(@y:Surface) ...
function f(@let y:Surface) ...
```

It would also be useful to allow these annotations on members of ES6 and TypeScript classes, but that's potentially much harder to implement properly.

Actually there's a generic solution: Anywhere in any kind of brace-enclosed "block" or at the top level, do this:
```
@flatjs name:Type
```
This declares "name" to have the given FlatJS type until the end of the block/program and hence name.whatever becomes subject to macro expansion in exactly the same way as SELF.whatever.  It can be used after the fact and on non-local names (names in outer scopes).  With this in the quiver, other forms such as ```@let``` can be introduced as sugar for the fundamental form, and where the sugar doesn't work we can do without it.

## Array syntax

Clearly picking up speed on the slippery slope here, but there is going to be enough type information available within methods to handle normal array syntax there:
```
@flatjs class Cls {
   xs : T.Array;
   @method foo() {
     v = SELF.xs[5]   // T.Array.at(xs, 5)
     SELF.xs[5] = v   // T.Array.setAt(xs, 5, v)
   }
}
```

This would also combine nicely with variable annotations, above.

## this as a shorthand for SELF

When porting code there will be rather a lot of replacements of ```this``` with ```SELF``` - for little good reason, it seems to me.  It may be that it should be an option to make this substitution behind the scenes.  (After which, presumably, SELF goes away and ```this``` is used everywhere.  We'll see.  One thought is that lowercase ```this``` means SELF within the method body, but that some token is still needed in the parameter list to remind everyone that there is a value being passed explicitly.  That token is SELF now but could be THIS, in uppercase, or (radically) this, in lower case.)

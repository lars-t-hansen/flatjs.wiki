These are probable high-value language ideas that are not yet ready to be filed as issues.

## Type aliases

Introduce type aliases: ```@flatjs type X = int32.atomic.Array```,  then ```X.set()``` and ```X.get()```.  This will reduce clutter significantly.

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

## this as a shorthand for SELF

When porting code there will be rather a lot of replacements of ```this``` with ```SELF``` - for little good reason, it seems to me.  It may be that it should be an option to make this substitution behind the scenes.  (After which, presumably, SELF goes away and ```this``` is used everywhere.  We'll see.  One thought is that lowercase ```this``` means SELF within the method body, but that some token is still needed in the parameter list to remind everyone that there is a value being passed explicitly.  That token is SELF now but could be THIS, in uppercase, or (radically) this, in lower case.)

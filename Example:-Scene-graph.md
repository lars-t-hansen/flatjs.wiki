## Scene graph

A simplified scene graph (game, ray tracer) might look like the following, if we use a structure (rather than a float32x4) to represent a point.

The example illustrates the following: A ```@set``` method on a structure to copy in values from a JS datum; the SELF shorthands to reference fields within methods; allocation and init methods; inheritance and virtual methods; method calls including virtual calls.

A full ray tracer using this kind of structure is in demo/ray0.

```
@flatjs struct Point {
    x:float64
    y:float64
    z:float64

    @set(SELF, v) {
       SELF.x = v.x
       SELF.y = v.y
       SELF.z = v.z
    }
} @end

@flatjs class Object {
    @virtual intersectsWith(SELF, otherObject) {
        throw "Pure"
    }
} @end

@flatjs class Sphere extends Object {
    center:Point
    radius:float64

    @method init(SELF, c, r) {
        SELF.center = c
        SELF.radius = r
        return SELF
    }

    @virtual intersectWith(SELF, otherObject) { ... }
} @end

@flatjs class Triangle extends Object {
    v1:Point
    v2:Point
    v3:Point

    @method init(SELF, v1, v2, v3) {
       SELF.v1 = v1
       SELF.v2 = v2
       SELF.v3 = v3
       return SELF
    }

    @virtual intersectWith(SELF, otherObject) { ... }
} @end

var objs = @new array(Object, 100)
var next = 0;
Object.Array.setAt(objs, next++, Sphere.init(@new Sphere, {x:10, y:10, z:20}, 1.5))
Object.Array.setAt(objs, next++, Triangle.init(@new Triangle, {x:5, y:5, z:0}, {x:4, y:4, z:0}, {x:3, y:3, z:0}))
console.log(Object.intersectWith(Object.Array.at(objs, 0), Object.Array.at(objs, 1)))
```
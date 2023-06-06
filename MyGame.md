# MyGame

MyGame - is the class, that is inherited from Game. This is a developer class for his own objects.

Example of usage:
```python
vs = VectorSpace([Vector([1, 0, 0]), Vector([0, 1, 0]), Vector([0, 0, 1])])
p1 = Point([0, 0, 0])
cs = CoordinateSystem(p1, vs)

globals.cs = cs

g = Game(cs, EntityList(Entity))
obj = g.get_object()()

camera = g.camera(Point([0, 0, 0]), draw_distance=100, fov=100,
                                        direction=Vector([1, 1, 1]))

a = camera.get_rays_matrix(10, 10)

myg = MyGame(cs, EntityList(Entity))

obj = myg.get_hyperellipsoid()(position=Point([200, 200, 200]), 
                               direction=Vector([2, 1, 89]), 
                               semiaxes=[100, 200, 50])
```

Fields:
* `cs` - CoordinateSystem of the Game.
* `entities`: EntityList, entities, that were created in an object of a Game.

Methods:
* `run()` - runs the game.
* `update()` - update structure of a game.
* `exit()` - stop game.
* `get_hyperellipsoid()` - return HyperEllispoid object.
* `get_hyperplane()` - return HyperPlane object.

# HyperPlane

This is a class, that represents a n-dimensional plane in the game.

Example of usage:
```python
vs = VectorSpace([Vector([1, 0, 0]), Vector([0, 1, 0]), Vector([0, 0, 1])])
p1 = Point([0, 0, 0])
cs = CoordinateSystem(p1, vs)

globals.cs = cs

g = Game(cs, EntityList(Entity))
obj = g.get_object()()

myg = MyGame(cs, EntityList(Entity))

obj = myg.get_hyperplane()(Point([1000, 1000, 1000]), normal=Vector([1, 1, 1]))

obj.planar_rotate([0, 1], 90)
```

Fields:
* `position` - position of the plane.
* `normal` - normal vector of the plane.

Methods:
* `planar_rotate(inds: list, angle: (int, float))` - rotates plane in requested axises.
* `rotate_3d(angles: list(int, float))` - rotates plane id 3 dimensions.
* `intersection_distance(ray: Ray)` - return a distance between ray and plane. If it is None, so func returns -1.


# HyperEllipsoid

This is a class, that represents a n-dimensional ellipsoid in the game.

Example of usage:
```python
vs = VectorSpace([Vector([1, 0, 0]), Vector([0, 1, 0]), Vector([0, 0, 1])])
p1 = Point([0, 0, 0])
cs = CoordinateSystem(p1, vs)

globals.cs = cs

g = Game(cs, EntityList(Entity))
obj = g.get_object()()

myg = MyGame(cs, EntityList(Entity))

obj = myg.get_hyperellipsoid()(position=Point([200, 200, 200]), 
                               direction=Vector([2, 1, 89]), 
                               semiaxes=[100, 200, 50])

obj.planar_rotate([0, 1], 90)
```

Fields:
* `position` - position of the ellipsoid.
* `direction` - direction of the ellipsoid.

Methods:
* `planar_rotate(inds: list, angle: (int, float))` - rotates ellipsoid in requested axises.
* `rotate_3d(angles: list(int, float))` - rotates ellipsoid id 3 dimensions.
* `intersection_distance(ray: Ray)` - return a distance between ray and ellipsoid. If it is None, so func returns -1.

# Canvas

Canvas is a field of objects.

Fields:
* `n` - size of a display in width.
* `m` - size of a display in height.
* `distances` - Matrix of distances for a camera to display.

Methods:
* `draw()` - drawing method.
* `update(camera: Camera)` - method, that updates distances matrix.

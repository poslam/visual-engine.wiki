# Game

Game is main file in the project. It is where the gameplay starts and stops.

Fields:
* `cs` - coordinate system, where game is in progress, `Coordinate System` object.
* `entities` - entities of the game, `EntityList` object.

Methods:
* `run()` - run a game.
* `update()` - run game's data update.
* `get_entity()` - returns `GameEntity` class, same as `Entity` class, but with with default parameter `cs`, that is taken from the `Game`.
* `get_ray()` - returns `GameRay` class, same as `Ray` class, but with with default parameter `cs`, that is taken from the `Game`.
* `get_object()` - returns `GameObject` class, inherited from `GameEntity`; it has it's own methods, that would be bellow.
* `get_camera()` - returns `GameCamera` class, inherited from `GameObject`; it has it's own methods, that would be bellow.

Example of usage:
```python
vs = VectorSpace([Vector([1, 0, 0]), Vector([0, 1, 0]), Vector([0, 0, 1])])
p1 = Point([0, 0, 0])
cs = CoordinateSystem(p1, vs)

game = Game(cs, EntityList(Entity))

game.run()
```

# Object

Fields:
* `id` - unique identifier of the `Object`.
* `cs` - `CoordinateSystem` object, coordinate system where `Object` is created.
* `position` - `Point` object, position of the `Object`.
* `direction` - `Vector` object, direction of the `Object`.

Methods:
* `set_property(property: string, value: any)` - add a property.
* `get_property(property: string)` - get property by key.
* `remove_property(property: string)` - remove property by key.
* `move(direction: Vector)` - move object using vector.
* `planar_rotate(inds: list[int], angle: (int, float))` - rotate direction vector plannary.
* `rotate_3d(angles: list[(int, float)])` - rotate direction vector in 3D.
* `set_position(position: Point)` - sets position of the object.
* `set_direction(direction: Vector)` - sets direction of the object.

Syntax sugar:
* `Obejct["property"]` - get a value of property from current object.
* `Object.property` - get a value of property from current object.
* `Object["property] = "Kirkorov"` - add new property or change existing with new value.
* `Object.property = "mashina"` - add new property or change existing with new value.

Example of usage:
```python
vs = VectorSpace([Vector([1, 0, 0]), Vector([0, 1, 0]), Vector([0, 0, 1])])
p1 = Point([0, 0, 0])
cs = CoordinateSystem(p1, vs)

game = Game(cs, EntityList(Entity))

obj = game.get_object()(position=Point([0, 0, 0]), direction=Vector([1, 1, 1]))

obj.move(Vector([1, 2, 3]))
```

# Camera

Fields:
* `id` - unique identifier of the `Camera`.
* `cs` - `CoordinateSystem` object, coordinate system where `Camera` is created.
* `position` - `Point` object, position of the `Camera`.
* `direction` - `Vector` object, direction of the `Camera`, can be None.
* `draw_distance` - (int, float), distance of drawing.
* `fov` - (int, float), field of view.
* `vfov` - (int, float), vertical point of view, can be None; if it is, so it is 2/3 of fov.
* `look_at` - `Point` object, place, where camera is directed, can be None.

Methods:
* `set_property(property: string, value: any)` - add a property.
* `get_property(property: string)` - get property by key.
* `remove_property(property: string)` - remove property by key.
* `move(direction: Vector)` - move object using vector.
* `planar_rotate(inds: list[int], angle: (int, float))` - rotate direction vector plannary.
* `rotate_3d(angles: list[(int, float)])` - rotate direction vector in 3D.
* `set_position(position: Point)` - sets position of the object.
* `set_direction(direction: Vector)` - sets direction of the object.
* `get_rays_matrix(n: int, m: int)` - return ray matrix, that is send by camera.

Syntax sugar:
* `Camera["property"]` - get a value of property from current camera.
* `Camera.property` - get a value of property from current camera.
* `Camera["property] = "Kirkorov"` - add new property or change existing with new value.
* `Camera.property = "mashina"` - add new property or change existing with new value.


Example of usage:
```python
vs = VectorSpace([Vector([1, 0, 0]), Vector([0, 1, 0]), Vector([0, 0, 1])])
p1 = Point([0, 0, 0])
cs = CoordinateSystem(p1, vs)

game = Game(cs, EntityList(Entity))

camera = game.get_camera()(position=Point([0, 0, 0]), direction=Vector([1, 1, 1]), draw_distance=100, fov=120)

camera.get_rays_matrix(1920, 1080)
```
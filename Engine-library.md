Engine library includes essential object of 3D modeling, such as: Ray, Identifier, Entity, EntityList. 

# Ray

Fields:
* `cs` - CoordinateSystem object, coordinate system where Ray is made.
* `initpoint` - Point object, initial point of a Ray.
* `direction` - Vector object, shows, what  direction of the current ray.
* `normalize()` - normalize direction Vector of a Ray.

# Identifier

Identifier serves other objects to have a unique name, so by that they can be identified.

Fields:
* `id` - a unique object, string formatted.

# Entity

Fields:
* `cs` - `CoordinateSystem` object, coordinate system where `Event` is made.
* `id` - unique identifier of the `Entity`.

Every `Entity` object have some set of parameters or properties, that can be added, changed and removed by merhods bellow.

Methods:
* `set_property(property: string, value: any)` - add a property.
* `get_property(property: string)` - get property by key.
* `remove_property(property: string)` - remove property by key.

Syntax sugar:
* `Entity["property"]` - get a value of property from current entity.
* `Entity.property` - get a value of property from current entity.
* `Entity["property] = "Kirkorov"` - add new property or change existing with new value.
* `Entity.property = "mashina" - add new property or change existing with new value.

# EntityList

Object to contain list of entities.

Fields:
* `entities` - list of entities.

Methods:
* `append(entity: Entity)` - add new entity to the `EntityList` object.
* `remove(entity_id: Identifier)` - remove entity by it's id from `EntityList` object.
* `get(entity_id: Identifier)` - get entity by it's id from `EntityList` object.
* `exec(func, *args, **kwargs)` - do a specific func to all entities from `EntitytList` object.

Syntax sugar:
* `EntityList[Identifier]` - get entity by it's id from `EntityList` object.
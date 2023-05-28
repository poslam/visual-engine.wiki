Game is main file in the project. It is where the gameplay starts and stops.

Fields:
* `cs` - coordinate system, where game is in progress, Coordinate System object.
* `entities` - entities of the game, EntityList object.

Methods:
* `run()` - run a game.
* `update()` - run game's data update.
* `get_entity()` - returns GameEntity class, same as Entity class, but with with default parameter `cs`, that is taken from the Game.
* `get_ray()` - returns GameRay class, same as Ray class, but with with default parameter `cs`, that is taken from the Game.
* `get_object()` - returns GameObject class, inherited from GameEntity; it has it's own methods, that would be bellow.
* `get_camera()` - returns GameCamera class, inherited from GameObject; it has it's own methods, that would be bellow.
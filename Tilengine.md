Tilengine handles all of the tile-based collisions and it draws the map on the screen.

# These are the functions that tilengine has:

**A constructor and deconstructor: (the tilengine allocates memory for the map)**
* tilengine(dataType getEngineWidth, dataType getEngineHeight, dataType getTileWidth, dataType getTileHeight);
* ~tilengine();

**Map loader:**
* void loadMap(mapDataType * getMap);

**Tile check function:**
* bool checkTile(dataType getX, dataType getY);

**And multiple collision detection functions(All of the collision detection functions require a refrence to the gameObject to get the coordinates and size of the object):**
* bool COLLISION_BELOW(gameObject * obj);
* bool COLLISION_ABOVE(gameObject * obj);
* bool COLLISION_LEFT(gameObject * obj);
* bool COLLISION_RIGHT(gameObject * obj);

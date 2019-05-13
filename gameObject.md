### gameObject.h handles all of the objects.
Gameobject stores these values for the objects:

* **hSpeed** and **vSpeed** (horizontal and vertical speed)
* **x** and **y** (position)
* **width** and **height** (size of the object [usually objects' bitmap size])
* ***bitmap** (pointer to the bitmap)
* bool **collidesWithGameobject(gameObject * obj)** (AABB collision detection between objects>)
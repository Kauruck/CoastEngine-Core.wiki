# vector2.crossProduct(Vector2 b)
Calculates the [cross product](https://en.wikipedia.org/wiki/Cross_product) of vector2 and b.
This returns a [Vector3](https://github.com/Kauruck/CoastEngine-Core/wiki/Vector3)

## Usage
```java
Vector2 a = new Vector2(2,3);
Vector2 b = new Vector2(5,7);
Vector3 c = a.crossProduct(b);
//c.getX() == 0
//c.getY() == 0
//c.getz() = -1
```
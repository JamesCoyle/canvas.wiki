```js
import Canvas2D from 'canvas/types/point';
```
## Instanciation
### Constructor
Creates a new `Point` instance.

#### Syntax
```js
new Point(x, y);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
x | float | The position in the X direction.
y | float | The position in the Y direction.

### From
Creates a new `Point` instance from an existing point. Useful for positioning an object in the same position as an existing object without linking the positions of both objects.

#### Syntax
```js
Point.from(point);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
point | [Point](Point) | An existing point to clone.

### ZERO
Gets a Point at the origin. Equivalent to `new Point(0, 0);`.

#### Syntax
```js
Point.ZERO;
```

## Properties
### X
Gets or sets the current X position.

#### Syntax
```js
console.log(point.x);
point.x = 10;
```

### Y
Gets or sets the current Y position.

#### Syntax
```js
console.log(point.y);
point.y = 10;
```

## Methods
### Add [chainable]
Adds the given vector to the current Point.

#### Syntax
```js
point.add(vector);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
vector | [Vector](Vector) | The vector to move the point by.

#### Returns
The current instance.

### Distance From
Returns the distance from the current point to the given point.

#### Syntax
```js
point.distanceFrom(point2);
```

#### Returns
The distance between the two points.
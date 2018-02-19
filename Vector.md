```js
import Canvas2D from 'canvas/types/vector';
```
## Instanciation
### Constructor
Creates a new `Vector` instance.

#### Syntax
```js
new Vector(x, y);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
x | float | The magnitude in the X direction.
y | float | The magnitude in the Y direction.

### From Angle
Creates a new `Vector` instance based on a given angle and magnitude.

#### Syntax
```js
Vector.fromAngle(angle, magnitude);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
angle | float | The direction of the vector.
magnitude | float | The magnitude of the vector in the direction of the angle.

### ZERO
Gets a vector with no magnitude. Equivalent to `new Vector(0, 0);`.

#### Syntax
```js
Vector.ZERO;
```

## Properties
### X
Gets or sets the current magnitude in the X direction.

#### Syntax
```js
console.log(vector.x);
vector.x = 10;
```

### Y
Gets or sets the current magnitude in the Y direction.

#### Syntax
```js
console.log(vector.y);
vector.y = 10;
```

### Angle
Gets the angle of the vector.

#### Syntax
```js
console.log(vector.angle);
```

### Magnitude
Gets the magnitude of the vector.

#### Syntax
```js
console.log(vector.magnitude);
```

## Methods
### Add [chainable]
Adds the given vector to the current vector.

#### Syntax
```js
vector.add(vector2);
```

#### Returns
The current instance.

### Scale [chainable]
Scales the current vector by the given percentage.

#### Syntax
```js
vector.scale(percentage);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
percentage | float | The percentage to scale the magnitude by.

#### Returns
The current instance.
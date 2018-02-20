## Methods
### Rotate [chainable]
Adds a rotation to the transform queue.

#### Syntax
```js
transform.rotate(angle);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
angle | float | The angle to rotate by.

#### Returns
The current instance.

### Translate [chainable]
Adds a translation to the transform queue.

#### Syntax
```js
transform.translate(x, y);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
x | float | The distance to move in the x-axis.
y | float | The distance to move in the y-axis.

#### Returns
The current instance.

### Translate X [chainable]
Adds a horizontal translation to the transform queue.

#### Syntax
```js
transform.translateX(x);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
x | float | The distance to move in the x-axis.

#### Returns
The current instance.

### Translate Y [chainable]
Adds a vertical translation to the transform queue.

#### Syntax
```js
transform.translateY(y);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
y | float | The distance to move in the y-axis.

#### Returns
The current instance.

### Translate Angle [chainable]
Adds a translation to the transform queue where the object is translated along the line defined by the given angle.

#### Syntax
```js
transform.translateAngle(angle, distance);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
angle | float | The angle along which to rotate.
y | float | The distance to move along the line defined by angle.

#### Returns
The current instance.

### Scale [chainable]
Adds a scale to the transform queue.

#### Syntax
```js
transform.scale(x[, y]);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
x | float | The scale factor to scale the x-axis by.
y | float | The scale factor to scale the y-axis by. If `undefined`, equals value set by `x`.

#### Returns
The current instance.

### Scale X [chainable]
Adds a horizontal scale to the transform queue.

#### Syntax
```js
transform.scaleX(value);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
value | float | The scale factor to scale the x-axis by.

#### Returns
The current instance.

### Scale Y [chainable]
Adds a vertical scale to the transform queue.

#### Syntax
```js
transform.scaleY(value);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
value | float | The scale factor to scale the y-axis by.

#### Returns
The current instance.
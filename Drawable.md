```js
import Canvas2D from 'canvas/types/drawable';
```
## Notes
This class is the base for all drawable components. You shouldn't directly create an instance but are free to extend this class to provide your own custom drawables.

## Properties

### Center
Gets the center point of the drawable.

#### Syntax
```js
console.log(drawable.center);
```

## Methods

### Move [chainable]
Moves the position of the drawable by the given vector.

#### Syntax
```js
drawable.move(vector);
```
#### Parameters
Parameter | Type | Description 
--- | --- | ---
vector | [Vector](Vector) | The vector to move the drawable by.

#### Returns
The current instance.
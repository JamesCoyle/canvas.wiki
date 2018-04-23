```js
import { Drawable } from 'canvas/types/drawable';
```
This class is the base for all drawable components. You shouldn't directly create an instance (the class isn't actually exported) but are free to extend this class to provide your own custom drawables. Generally you will only ever need to extend `Drawable`'s child classes.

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

### Fill [chainable]
Changes the fill color of the drawable.

#### Syntax
```js
drawable.fill(color);
```
#### Parameters
Parameter | Type | Description 
--- | --- | ---
color | [Color](Color) or [CSSColorString](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value) | A color instance defining which color to use for the background fill.

#### Returns
The current instance.


### Stroke [chainable]
Changes the stroke style of the drawable.

#### Syntax
```js
drawable.stroke(color, width);
```
#### Parameters
Parameter | Type | Description 
--- | --- | ---
color | [Color](Color) or [CSSColorString](https://developer.mozilla.org/en-US/docs/Web/CSS/color_value) | A color instance defining which color to use for the stroke fill.
width | float | The width of the stroke in pixels.

#### Returns
The current instance.

### Transform [chainable]
Applies transform styles to the drawable.

#### Syntax
```js
drawable.transform(transform);
```
#### Parameters
Parameter | Type | Description 
--- | --- | ---
transform | [Transform](Transform) | An instance of [Transform](Transform) to apply.

Note: Setting the transform overwrites any previous transform applied. To add to an existing transform you must modify the transform instance directly.

#### Returns
The current instance.

### Clear Transform [chainable]
Removes transform styles from the drawable.

#### Syntax
```js
drawable.clearTransform();
```

#### Returns
The current instance.
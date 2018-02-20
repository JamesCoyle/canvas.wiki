```js
import Color from 'canvas/types/color';
```
The Color class provides an easy way to define and adjust color values in javascript. Values can then be converted to a number of CSS-style color strings allowing for conversions between color formats.

## Instantiation
### Constructor
Creates a new `Color` instance.

#### Syntax
```js
new Color(color);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
color | string | A valid CSS color value.

### From
Creates a new `Color` instance from an existing color.

#### Syntax
```js
Color.from(color);
```

### From RGB
Creates a new `Color` instance from RGB values.

#### Syntax
```js
Color.fromRGB(red, green, blue[, alpha]);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
red | integer | A value between 0 and 255.
green | integer | A value between 0 and 255.
blue | integer | A value between 0 and 255.
alpha | float | A percentage value.

### From HSL
Creates a new `Color` instance from HSL values.

#### Syntax
```js
Color.fromHSL(hue, saturation, lightness[, alpha]);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
hue | integer | The hue angle.
saturation | float| A percentage value.
lightness | float | A percentage value.
alpha | float | A percentage value.

### DEFAULT
Gets the default color value. Equivalent to `new Color('rgba(0, 0, 0, 0)');`.

#### Syntax
```js
Color.DEFAULT;
```

## Properties

### RGB
Gets an RGB representation of the color.

#### Syntax
```js
console.log(color.rgb);
```

### RGBA
Gets an RGB representation of the color with alpha.

#### Syntax
```js
console.log(color.rgba);
```

### HSL
Gets an HSL representation of the color.

#### Syntax
```js
console.log(color.hsl);
```

### HSLA
Gets an HSL representation of the color with alpha.

#### Syntax
```js
console.log(color.hsla);
```

### HEX
Gets a hexadecimal representation of the color.

#### Syntax
```js
console.log(color.hex);
```

### Hue
Gets the current hue angle.

#### Syntax
```js
console.log(color.hue);
```

### Saturation
Gets the current saturation.

#### Syntax
```js
console.log(color.saturation);
```

### Lightness
Gets the current lightness.

#### Syntax
```js
console.log(color.lightness);
```

### Alpha
Gets the current alpha value.

#### Syntax
```js
console.log(color.alpha);
```

### Red
Gets the current red value.

#### Syntax
```js
console.log(color.red);
```

### Green
Gets the current green value.

#### Syntax
```js
console.log(color.green);
```

### Blue
Gets the current blue value.

#### Syntax
```js
console.log(color.blue);
```

## Methods

### Rotate [chainable]
Rotates the current hue angle by the given value.

#### Syntax
```js
color.rotate(degrees);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
degrees | float | The amount to rotate the hue by.

#### Returns
The current instance.

### Complimentary [chainable]
Sets the hue value to the color directly opposite in the color wheel.

#### Syntax
```js
color.complimentary();
```

#### Returns
The current instance.

### Set Hue [chainable]
Explicitly sets the value of hue.

#### Syntax
```js
color.setHue(hue);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
hue| float | The value to assign to the hue.

#### Returns
The current instance.

### Saturate [chainable]
Increases the saturation by the given amount.

#### Syntax
```js
color.saturate(amount);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
amount | float | The amount to increase saturation by. Values are between 0 and 1.

#### Returns
The current instance.


### Desaturate [chainable]
Decreases the saturation by the given amount.

#### Syntax
```js
color.desaturate(amount);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
amount | float | The amount to decrease saturation by. Values are between 0 and 1.

#### Returns
The current instance.

### Grayscale [chainable]
Removes saturation completely leaving a grayscale shade.

#### Syntax
```js
color.grayscale();
```

#### Returns
The current instance.


### setSaturation [chainable]
Explicitly sets the saturation value.

#### Syntax
```js
color.setSaturation(value);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
value | float | The value for saturation. Values are between 0 and 1.

#### Returns
The current instance.


### Lighten [chainable]
Increases the lightness by the given amount.

#### Syntax
```js
color.lighten(amount);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
amount | float | The amount to increase lightness by. Values are between 0 and 1.

#### Returns
The current instance.


### Darken [chainable]
Decreases the lightness by the given amount.

#### Syntax
```js
color.darken(amount);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
amount | float | The amount to decrease lightness by. Values are between 0 and 1.

#### Returns
The current instance.


### Invert [chainable]
Inverts the lightness value. Light becomes dark, dark becomes light. 

#### Syntax
```js
color.invert();
```

#### Returns
The current instance.


### Set Lightness [chainable]
Explicitly sets the lightness value.

#### Syntax
```js
color.setLightness(value);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
value | float | The value for lightness. Values are between 0 and 1.

#### Returns
The current instance.


### Opacify [chainable]
Increases the alpha value by the given amount.

#### Syntax
```js
color.opacify(amount);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
amount | float | The amount to increase the alpha by. Values are between 0 and 1.

#### Returns
The current instance.

### Transparentize [chainable]
Decreases the alpha value by the given amount.

#### Syntax
```js
color.transparentize(amount);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
amount | float | The amount to decrease the alpha by. Values are between 0 and 1.

#### Returns
The current instance.


### Set Alpha [chainable]
Explicitly sets the alpha value.

#### Syntax
```js
color.setAlpha(value);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
value | float | The value for alpha. Values are between 0 and 1.

#### Returns
The current instance.

### Red Shift [chainable]
Adjust the red value by the given amount.

#### Syntax
```js
color.redShift(amount);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
amount | float | The amount to adjust the red value by. Values are between -255 and 255.

#### Returns
The current instance.

### Set Red [chainable]
Explicitly set the red value.

#### Syntax
```js
color.setRed(value);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
value | float | The value for red. Values are between 0 and 255.

#### Returns
The current instance.

### Green Shift [chainable]
Adjust the green value by the given amount.

#### Syntax
```js
color.greenShift(amount);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
amount | float | The amount to adjust the green value by. Values are between -255 and 255.

#### Returns
The current instance.

### Set Green [chainable]
Explicitly set the green value.

#### Syntax
```js
color.setGreen(value);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
value | float | The value for green. Values are between 0 and 255.

#### Returns
The current instance.

### Blue Shift [chainable]
Adjust the blue value by the given amount.

#### Syntax
```js
color.blueShift(amount);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
amount | float | The amount to adjust the blue value by. Values are between -255 and 255.

#### Returns
The current instance.

### Set Blue [chainable]
Explicitly set the blue value.

#### Syntax
```js
color.setBlue(value);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
value | float | The value for blue. Values are between 0 and 255.

#### Returns
The current instance.

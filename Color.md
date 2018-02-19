```js
import Canvas2D from 'canvas/types/color';
```
## Instanciation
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

***

***

***

***




## Methods

### Distance From
Returns the minimum distance of a point from the line.

#### Syntax
```js
line.distanceFrom(point);
```
#### Parameters
Parameter | Type | Description 
--- | --- | ---
point | [Point](Point) | The point to find the distance from.

#### Returns
The distance between the point and the closest point on the line.

### Get Point At
Gets a point which is the given percentage along the line.

#### Syntax
```js
line.getPointAt(percentage);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
percentage | float | A percentage value.

#### Returns
A [`Point`](Point) representing the point on the line that falls at the given percentage from the start point.
***

***

***

***

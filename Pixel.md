```js
import Canvas2D from 'canvas/types/pixel';
```
## Instanciation
### Constructor
Creates a new `Pixel` instance.

#### Syntax
```js
new Pixel(position, color);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
position | [Point](Point) | The position of the pixel.
color | [Color](Color) | The color of the pixel.

## Properties
### Position
Gets or sets the position of the pixel.

#### Syntax
```js
console.log(pixel.position);
pixel.position = new Point(10, 20);
```

### Color
Gets or sets the color of the pixel.

#### Syntax
```js
console.log(pixel.color);
pixel.color = new Color('red');
```

## Methods

### Draw
Draws the pixel to the canvas

#### Syntax
```js
pixel.draw();
```

```js
import { ImageDrawable } from 'canvas/types/drawable';
```

Extends [Drawable](Drawable) by providing functionality specific to image based objects.

## Additional Methods

### Draw [chainable]
Draws the drawable object on screen.

#### Syntax
```js
drawable.draw(ctx);
```
#### Parameters
Parameter | Type | Description 
--- | --- | ---
ctx | CanvasRenderingContext2D | The canvas rendering context on which to draw.

#### Returns
The current instance.

## Extending
To create a custom image drawable, simply extend this class and override the `drawImage(ctx)` method. The `drawImage(ctx)` method should call the drawImage method of [CanvasRenderingContext2D](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D).
```js
import { PathDrawable } from 'canvas/types/drawable';
```

Extends [Drawable](Drawable) by providing functionality specific to path based objects.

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
To create a custom path drawable, simply extend this class and override the `drawPath(ctx)` method. The `drawPath(ctx)` does not need to call begin path and should only consist of calls to [CanvasRenderingContext2D](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D) methods which add to the path. 
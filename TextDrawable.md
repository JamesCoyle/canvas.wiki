Extends [Drawable](Drawable) by providing functionality specific to text based objects.

```js
import { TextDrawable } from 'canvas/types/drawable';
```

## Additional Methods

### Font [chainable]
Sets the current font style.

#### Syntax
```js
drawable.font(size, family[, weight, style, variant]);
```
#### Parameters
Parameter | Type | Description 
--- | --- | ---
size | float | The size of the text in pixels.
family | string | The font family to use. Accepts a CSS `font-family` string.
weight | string | The font weight to use. Accepts a CSS `font-weight` string. Defaults to `normal`.
style | string | The font style to use. Accepts a CSS `font-style` string. Defaults to `normal`.
variant | string | The font variant to use. Accepts a CSS `font-variant` string. Defaults to `normal`.

#### Returns
The current instance.

### Align [chainable]
Aligns the text horizontally and vertically.

#### Syntax
```js
drawable.align(horizontal, vertical);
```
#### Parameters
Parameter | Type | Description 
--- | --- | ---
horizontal | string | A value for [horizontal alignment](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/textAlign).
vertival | string | A value for [verticalalignment](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/textBaseline).

#### Returns
The current instance.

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
To create a custom text drawable, simply extend this class and override the `drawText(ctx)` method. The `drawText(ctx)` method should only call `ctx.fillText()` and/or `ctx.strokeText()`.
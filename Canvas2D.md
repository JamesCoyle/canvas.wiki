```js
import Canvas2D from 'canvas/canvas-2d';
```
## Instanciation
### Constructor
Creates a new canvas instance and 2d drawing context.

#### Syntax
```js
new Canvas2D(width, height[, parent, fallback]);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
width | integer | The width of the canvas in pixels.
height | integer | The height of the canvas in pixels.
parent | Element | The element to attach the canvas to. If not a valid Element the canvas will not be attached.
fallback | string | The fallback content to display within the element.

### From
Creates a new drawing context from an existing canvas element.

#### Syntax
```js
Canvas2D.from(canvas);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
canvas | Element | Reference to an existing canvas element.


## Properties

### Width
Gets or sets the canvas width.

#### Syntax
```js
console.log(canvas.width);
canvas.width = 200;
```

### Height
Gets or sets the canvas height.

#### Syntax
```js
console.log(canvas.height);
canvas.height = 200;
```

### Center
Gets the center of the canvas as a `Point`

#### Syntax
```js
console.log(canvas.center);
```

## Methods

### Update
Callback within which drawables should be updated.

#### Syntax
```js
canvas.update((ctx, delta) => {
    // update drawables here
});
```
#### Parameters
Parameter | Type | Description 
--- | --- | ---
ctx | CanvasRenderingContext2D | The context onto which drawables are drawn.
delta | integer | The time since update was last called.

#### Returns
The current instance. Chainable.

### Draw
Callback within which drawables should be drawn.

#### Syntax
```js
canvas.draw((ctx) => {
    // draw drawables here
});
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
ctx | CanvasRenderingContext2D | The context onto which drawables are drawn.

#### Returns
The current instance. Chainable.

### Start
Starts the loop which calls update and draw every frame.

#### Syntax
```js
canvas.start();
```

#### Returns
The current instance. Chainable.

### Pause
Pauses the main loop. Calling start while paused will progress the animation forward by a frame.

#### Syntax
```js
canvas.pause();
```

#### Returns
The current instance. Chainable.

### Resume
Resumes the main loop.

#### Syntax
```js
canvas.resume();
```

#### Returns
The current instance. Chainable.
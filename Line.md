```js
import Canvas2D from 'canvas/types/line';
```
## Instanciation
### Constructor
Creates a new `Line` instance.

#### Syntax
```js
new Line(start, end);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
start | [Point](Point) | The start point of the line.
end | [Point](Point) | The end point of the line.

## Properties

### Length
Gets the current length of the line.

#### Syntax
```js
console.log(line.length);
```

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
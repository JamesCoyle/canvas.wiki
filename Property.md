The property class is used to pass values by reference. The reference to the property instance can be passed to any method that is expecting a primitive type. The value of the instance can then be changed as required from outside that method and the changes will be reflected in any stored values that were made inside the method. 

```js
import Property from 'canvas/types/property';
```
## Instantiation
### Constructor
Creates a new `Property` instance.

#### Syntax
```js
new Property(value);
```

#### Parameters
Parameter | Type | Description 
--- | --- | ---
value | any | The value to store.

## Properties
### Value
Gets or sets the stored value

#### Syntax
```js
console.log(property.value);
property.value = 7;
```

## Methods
### Value Of
Gets the stored value

#### Syntax
```js
console.log(property.valueOf());
console.log(property + property);
```

### To String
Gets the string representation of the stored value

#### Syntax
```js
console.log(property.toString());
```


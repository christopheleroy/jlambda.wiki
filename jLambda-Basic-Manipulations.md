This page explains a few basic operators of jLambda, or those you'd expect to use first in your exploration of jLambda.

## Pluck: grab properties from your objects

Like pluck in _underscore/lodash_, pluck in jLambda grabs properties from objects in your stream.
But also, pluck can be used to grab properties of objects within an object, or rename properties.

```javascript
input: [ {"age":30, "name":"Tom"}, {"age":40, "name":"Bob", "lbs":199}, {"age":25, "name":"Alice"} ]
program: {"pluck":"age"}
output: [30,40,25]

other program: {"pluck": {"Age": "age", "User":"name"}}
other output: [ {"Age":30, "User":"Tom"}, {"Age":40, "User": "Bob"}, {"Age":25, "User":"Alice"} ]
```


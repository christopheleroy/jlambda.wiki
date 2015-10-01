This page explains a few basic operators of jLambda, or those you'd expect to use first in your exploration of jLambda.

## Pluck: grab properties from your objects

Like pluck in _underscore/lodash_, pluck in jLambda grabs properties from objects in your stream.
But also, pluck can be used to grab properties of objects within an object, or rename properties.

```javascript
input: [ {"age":30, "name":"Tom"}, {"age":40, "name":"Bob", "lbs":199}, 
         {"age":25, "name":"Alice"} ]
program: {"pluck":"age"}
output: [30,40,25]

other program: {"pluck": {"Age": "age", "User":"name"}}
other output: [ {"Age":30, "User":"Tom"}, {"Age":40, "User": "Bob"}, 
                 {"Age":25, "User":"Alice"} ]
```

For more complex structure, you can use pluck to navigate and grab properties deep in the structure.

```javascript
input: 
 [ {"name":"Tom", "work": { "function":"President", "employer": "Acme Industries", 
              "benefits": {"vacation": 22, "pay": 76011}},
{"name":"Bob", "work": { "function":"Janitor", "employer": "Chicago Schools", 
               "benefits": {"vacation": 9, "pay": 16011}}]

program: {"pluck": {"user":"name", "title":["work", "function"], 
                                   "salary": ["benefits", "pay"]}
output:
 [ {"user":"Tom", "title":"President", "salary": 76011}, 
   {"user":"Bob", "title": "Janitor", "salary": 16011 } ]
```



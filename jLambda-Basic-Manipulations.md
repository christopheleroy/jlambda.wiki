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

### Pluck to walk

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

### Pluck to pick
Pluck is a very common operation, but sometimes you just want to restrict the number of properties to be kept, but you don't want to rename them and you don't want to walk down the structure.
You can use the "pick" form of pluck:

```javascript
{"pluck": {"abc":"abc", "def":"def", "xyz":"xyz"}}
is the same as :
{"pluck":[], "pick":["abc", "def", "xyz"]}

for input :
[ {"abc":1, "def":2, "rst":3, "qwe": 7, "xyz":10},
  {"abc":9, "def":3, "rst":5, "qwe": 1, "xyz":3.14} ]
you would get the output:
[ {"abc":1, "def":2, "xyz":10}, {"abc":9, "def":3, "xyz": 3.14} ]
```

# f-operations: id, paste and regexp

The f-class operators are a collection of simple operators that may be intuitive. They share some refinements, however not all that consistently and we won't see those refinements at first. 
but for now, let's consider three f-operations

## Identity: f-id
The ```{"f":"id"}``` operation is an operation that returns its input. It does nothing really, although, when you see the refinements, you might appreciate it.

## Joining strings together, concatenate with f-paste
the f-paste operation takes a stream of string-arrays (or streamset) and joins the string-arrays into a single string, by a separator.

```
input: [ ["abra", "cada", "bra"], ["ope", "n ses", "ame"], ["unde", "rsto", "od!"]}
program: {"f":"paste", "sep":""}
output: ["abracadabra", "open sesame", "understood!"]

with program {"f":"paste", "sep":"@"}
output will be : ["abra@cada@bra", "ope@n ses@ame", "under@rsto@od!"]
```



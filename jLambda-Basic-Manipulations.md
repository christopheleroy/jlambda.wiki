[Previously: [[jLambda Input Types]] ]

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

See Also: [p009-pluck test case](../blob/master/tests/jlsh-test/p009-pluck.json) and [p010-pluck-plus test case](blob/master/tests/jlsh-test/p010-pluck-plus.json)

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
See also [the adapt section of p020 test case ](../blob/master/tests/jlsh-test/p020-async-earthquakes-adapt.json)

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

See also the [p026-pluck-pick test case](blob/master/tests/jlsh-test/p026-pluck-pick.json) 
# Chains: composition

The _chain_ operator is used to compose several jLambda expression, chaining one after the other.
Ittakes an array of jLambda expressions and applies the list of expression one after the other, the output of a step being used as the input for the next step.

We will see examples in the next section below, but see also [p008-chain test case](../blob/master/tests/jlsh-test/p008-chain.json), and the [p003-square test case](../blob/master/tests/jlsh-test/p002-square.json)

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

f-paste is also equipped with a way to enrich your objects with concatenated operations, with the _apply_ attributes.
in ```{"f":"paste", "sep":"-", "apply": {"birthDay": ["bdDay", "bdMonth", "bdYear"], 
                                         "graduationDay": ["grDay", "grMonth", "grYear"],
                                         "telephone": ["area", "phone"] }```
the properties bdDay, bdMonth, bdYear will be joined to make the birthDay, the grDay, grMonth and grYear will be joined to make the graduationDay and the area and phone will be joined to make a telephone number.
```javascript
input:
[ {"name":"Bob", "bDay": 1, "bdMonth": "Feb", "bdYear": 1949, "grDay":10, "grMonth":"Mar", "grYear": 1981,
                 "area": 952, "phone":3128991 },
{"name":"Bill", "bDay": 21, "bdMonth": "Aug", "bdYear": 1979, "grDay":12, "grMonth":"Mar", "grYear": 1981,
                 "area": 617, "phone":9129112 } ]

output:
[ {"name":"Bob", "bDay": 1, "bdMonth": "Feb", "bdYear": 1949, "grDay":10, "grMonth":"Mar", "grYear": 1981,
                 "area": 952, "phone":3128991,
                 "birthDay": "1-Feb-1949", "graduationDay":"10-Mar-1981",
                 "telephone": "952-3128991" },
{"name":"Bill", "bDay": 21, "bdMonth": "Aug", "bdYear": 1979, "grDay":12, "grMonth":"Mar", "grYear": 1981,
                 "area": 617, "phone":9129112,
                 "birthDay":"21-Aug-1979", "graduationDay":"12-Mar-1981",
                 "telephone":"617-9129112" } ]

Now, for an example for chain. The same input with the below program:
{"chain": [
  {"f":"paste", "sep":"-", "apply": {"birthDay": ["bdDay", "bdMonth", "bdYear"], 
                                         "graduationDay": ["grDay", "grMonth", "grYear"],
                                         "telephone": ["area", "phone"] },
  {"pluck":[], "pick":["name","birthDay", "telephone"}
]}

will have the below output:
[ {"name":"Bob", "birthDay": "1-Feb-1949", "telephone": "952-3128991" },
{"name":"Bill", "birthDay":"21-Aug-1979", "telephone":"617-9129112" } ]
```

## f-regexp: pattern matching, replacing

The f-regexp operator gives you access to the powerful wizardry of regular expressions.
You can either use them in a _test context_ (for example, with operator _grep_) or you can effect the replacement on the object passed the input stream.

```{"f":"regexp", "match":"puny"}``` will match elements of a stream of strings, and match to the 'puny' string.
```{"f":"regexp", "match":"puny", "from":"size"}``` will match elements of a stream of objects, and match to the 'puny' string of the 'size' property (note that this is a partial match).
```{"f":"regexp", "match":"^puny$", "replace":"BIG", "from":"size"}``` will match elements of a stream of objects and replace the size property with value BIG when its value is the exact match 'puny'. 
```{"f":"regexp", "match":"^(\d)-", replace:"0$1-", "fields": ["birthDay", "graduationDay"]}``` will effect the ```s/^(\d)-/0$1-/``` regexp replacement on several fields: the birthDay and the graduationDay (this is padding the days with a zero for those that have a single digit for the day).



jLambda is _stream oriented_, but what does this mean?

jLambda aims at processing large sets of data from disparate webservices. The basic idea is that you query a webservice to be informed by a long list of objects. A list of objects is _a stream_.

The basic input types for jLambda expressions are:
* stream: array of objects (e.g the list of books borrowed by a patron) or array of numbers  or array of strings
* stream set: a number of streams (e.g the list of books borrowed by a patron, the list of librarians at a branch, and the list of books ordered last month); you will see this as an array of arrays, but think of a number of results from different services (or a number of similar services)
* an object: a raw json object
* a map : looks like a json object, but most of the properties of this object are arrays (streams)
* a scalar: number, string, boolean etc. 

The difference between map and object is not all clear for jLambda, because jLambda focuses on stream and streamset, and you need not think about this difference much.

When we say that jLambda focuses on streams and streamset, we mean that most operators are stream oriented. They defined an action that is best understood at the object level, but the action is actual on the stream of objects.

Example: ``` {"pluck":"age"} ``` is an operation that transforms a stream of objects into a stream of numbers, each number taken from the property "age" from these objects. But typically, if your input data is an object, it will extract the property from that object and your output will be scalar.
If you want to apply the _pluck_ operation to each stream of your stream set, you can use the _map_ operator: ``` {"map": {"pluck": "age"} } ``` etc.

## example
```javascript
//common data
var daex = require('./index')
var obj = [
  {
    name: 'abc',
    type: 'array',
    age: 20
  },
  {
    name: 'pqr',
    type: 'string',
    age: 20
  },
  {
    name: 'xyz',
    type: 'array',
    age: 22
  },
  {
    name: 'ghi',
    type: 'array',
    age: 20
  },
  {
    name: 'mno',
    type: 'number',
    age: 20
  }
]
```

```javascript
//e.g. 1
daex.removeFields(obj,['name'])
console.log(obj)

//Output
//[ { type: 'array', age: 20 },
//  { type: 'string', age: 20 },
//  { type: 'array', age: 22 },
//  { type: 'array', age: 20 },
//  { type: 'number', age: 20 } ]
```

```javascript
//e.g. 2
daex.removeFields(obj,['name'],{'type':'array'})
console.log(obj)

//Output
//[ { type: 'array', age: 20 },
//  { name: 'pqr', type: 'string', age: 20 },
//  { type: 'array', age: 22 },
//  { type: 'array', age: 20 },
//  { name: 'mno', type: 'number', age: 20 } ]
```

```javascript
//e.g. 3
daex.removeFields(obj[0],['name'],{'type':'string'})
console.log(obj)

//Output
//[ { name: 'abc', type: 'array', age: 20 },
//  { name: 'pqr', type: 'string', age: 20 },
//  { name: 'xyz', type: 'array', age: 22 },
//  { name: 'ghi', type: 'array', age: 20 },
//  { name: 'mno', type: 'number', age: 20 } ]

//i.e. field 'name' not removed from obj[0] as it does not satisfy the query
```

```javascript
//e.g. 4
daex.removeFields(obj[0],['name'],{'type':'array'})
console.log(obj)

//Output
//[ { type: 'array', age: 20 },
//  { name: 'pqr', type: 'string', age: 20 },
//  { name: 'xyz', type: 'array', age: 22 },
//  { name: 'ghi', type: 'array', age: 20 },
//  { name: 'mno', type: 'number', age: 20 } ]

//i.e. field 'name' removed from obj[0] as it satisfy the query
```
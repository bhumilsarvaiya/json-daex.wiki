The function will return an array of all objects in array which satisfy the query passed.

If no object satisfy the condition, blank array will be returned.

```javascript
var daex = require('json-daex')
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

console.log(daex.getAll(obj,{'type':'array'}))
//get all objects with type: array
// Output: [ { name: 'abc', type: 'array', age: 20 },
//           { name: 'xyz', type: 'array', age: 22 },
//           { name: 'ghi', type: 'array', age: 20 } ]

console.log(daex.getAll(obj,{'type':'array','age':20}))
//get all objects with type: array and age: 20
// Output: [ { name: 'abc', type: 'array', age: 20 },
//           { name: 'ghi', type: 'array', age: 20 } ]
```
The function will return an array of objects in array except which satisfy the query passed.

If all object satisfy the condition, blank array will be returned.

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

console.log(daex.except(obj,{'type':'array'}))
//returns all objects which do not have type: array
// Output: [ { name: 'pqr', type: 'string', age: 20 },
//           { name: 'mno', type: 'number', age: 20 } ]
```
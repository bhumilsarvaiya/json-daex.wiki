### indexFirst(arrayObject, query)

The function will return index of **first** object in array which satisfy the query passed.

If no object satisfy the condition, **null** will be returned.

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

console.log(daex.indexFirst(obj,{'type':'array'}))
//get index of first object with type: array
// Output: 0
```
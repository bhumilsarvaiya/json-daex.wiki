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
daex.updateFirstN(obj,{'age':12},2)
console.log(obj)

//Output
//[ { name: 'abc', type: 'array', age: 12 },
//  { name: 'pqr', type: 'string', age: 12 },
//  { name: 'xyz', type: 'array', age: 22 },
//  { name: 'ghi', type: 'array', age: 20 },
//  { name: 'mno', type: 'number', age: 20 } ]
```

```javascript
//e.g. 2
daex.updateFirstN(obj,{'age':12},2,{'type':'array'})
console.log(obj)

//Output
//[ { name: 'abc', type: 'array', age: 12 },
//  { name: 'pqr', type: 'string', age: 20 },
//  { name: 'xyz', type: 'array', age: 12 },
//  { name: 'ghi', type: 'array', age: 20 },
//  { name: 'mno', type: 'number', age: 20 } ]
```

```javascript
//e.g. 3
daex.updateFirstN(obj,{'newField':123},2)
console.log(obj)

//Output
//[ { name: 'abc', type: 'array', age: 20, newField: 123 },
//  { name: 'pqr', type: 'string', age: 20, newField: 123 },
//  { name: 'xyz', type: 'array', age: 22 },
//  { name: 'ghi', type: 'array', age: 20 },
//  { name: 'mno', type: 'number', age: 20 } ]
```
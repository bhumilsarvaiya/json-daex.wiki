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
daex.removeLast(obj)
console.log(obj)

//Output
//[ { name: 'abc', type: 'array', age: 20 },
//  { name: 'pqr', type: 'string', age: 20 },
//  { name: 'xyz', type: 'array', age: 22 },
//  { name: 'ghi', type: 'array', age: 20 } ]
```

```javascript
//e.g. 2
daex.removeLast(obj,{'type':'array'})
console.log(obj)

//Output
//[ { name: 'abc', type: 'array', age: 20 },
//  { name: 'pqr', type: 'string', age: 20 },
//  { name: 'xyz', type: 'array', age: 22 },
//  { name: 'mno', type: 'number', age: 20 } ]
```

```javascript
//e.g. 3
daex.removeLast(obj,{'type':'array','age':22})
console.log(obj)

//Output
//[ { name: 'abc', type: 'array', age: 20 },
//  { name: 'pqr', type: 'string', age: 20 },
//  { name: 'ghi', type: 'array', age: 20 },
//  { name: 'mno', type: 'number', age: 20 } ]
```
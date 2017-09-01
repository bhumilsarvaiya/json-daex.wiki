```javascript
//common data
data = {
  'github:package': {
    "-id": "package_1",
    "master":"bhumilsarvaiya",
    "github:branch": {
      "-id": "branch_1",
      "-name": "B1",
      "github:createdAt": "Some Date"
    },
    "github:developer": [
      {
        "-id": "Task_1ggqzmz",
        "user": "abc",
        "github:commits": 20,
      },
      {
        "-id": "Task_0ngdtkp",
        "user": "xyz",
        "github:commits": 10,
      }
    ]
  }
}
```

```javascript
//e.g. 1
daex.alterFields(data,{'github':'GIT'})
console.dir(data,{depth : null})

//Output
//{ 'GIT:package': 
// { '-id': 'package_1',
//   master: 'bhumilsarvaiya',
//   'GIT:branch': 
//    { '-id': 'branch_1',
//      '-name': 'B1',
//      'GIT:createdAt': 'Some Date' },
//   'GIT:developer': 
//    [ { '-id': 'Task_1ggqzmz', user: 'abc', 'GIT:commits': 20 },
//      { '-id': 'Task_0ngdtkp', user: 'xyz', 'GIT:commits': 10 } ] } }
```

```javascript
//e.g. 2
daex.alterFields(data,{'github:':'','-':''})
console.dir(data,{depth : null})

//Output
//{ package: 
//  { master: 'bhumilsarvaiya',
//    id: 'package_1',
//    branch: { id: 'branch_1', name: 'B1', createdAt: 'Some Date' },
//    developer: 
//     [ { user: 'abc', id: 'Task_1ggqzmz', commits: 20 },
//       { user: 'xyz', id: 'Task_0ngdtkp', commits: 10 } ] } }
```

```javascript
//e.g. 3
daex.alterFields(data,{'github:':'','-':'','user':'name'})
console.dir(data,{depth : null})

//Output
//{ package: 
//   { master: 'bhumilsarvaiya',
//     id: 'package_1',
//     branch: { id: 'branch_1', name: 'B1', createdAt: 'Some Date' },
//     developer: 
//      [ { id: 'Task_1ggqzmz', name: 'abc', commits: 20 },
//        { id: 'Task_0ngdtkp', name: 'xyz', commits: 10 } ] } }
```
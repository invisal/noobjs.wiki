A priority queue is abstract data structure that provides constant time lookup of the smallest (by default) element, at the expense of logarithmic insertion and extraction.

### Constructor
```javascript
new PriorityQueue(comparison = null)
```
- `comparison` argument is null by default. 
- If `comparison` is null, the smallest element will be at the top.

### Methods
| Method | Description |
|----|----|
| `top()` | Accesses the top element |
| `size()` | Returns the number of elements  |
| `push(v)` | Inserts element |
| `pop()` | Returns and removes the top element |

### Examples

```javascript
var { PriorityQueue} = require('noobjs').Collections;

var p = new PriorityQueue();
p.push(7);
p.push(6);
p.push(8);

console.log(p.pop(), p.pop(), p.pop());
// 6 7 8
```
A user-provided comparison function can also be provided.

```javascript
var { PriorityQueue} = require('noobjs').Collections;

var p = new PriorityQueue( (a, b) => a.math + a.physic > b.math + b.physic );

p.push({ id: 1, math:90, physic:10 });
p.push({ id: 2, math:50, physic:30 });
p.push({ id: 3, math:60, physic:70 });
p.push({ id: 4, math:70, physic:15 });

console.log(p.pop());
// { id: 3, math:60, physic:70 }
```
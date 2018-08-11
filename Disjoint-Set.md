### Methods
| Method | Description |
|----|----|
| `union(x, y)` | Connect x with y |
| `count()` | Count number of disjoint set |
| `connected(x, y)` | Check if x and y are in the same set |

### Examples

```javascript
const { DisjointSet } = noobjs;

// Create 11 nodes
let nodes = new DisjointSet(11);
nodes.union(0, 1);
nodes.union(1, 2);
nodes.union(5, 6);
nodes.union(2, 6);
nodes.union(3, 4);
nodes.union(10, 3);
nodes.union(8, 9);

// [ { 0, 1, 2, 5, 6 }, { 7 }, { 8, 9 }, { 3, 10 } ]

console.log(nodes.count()); 
// 4 groups

console.log(nodes.connected(7, 8));
// false, 7 and 8 are not in the same group

console.log(nodes.connected(1, 6));
// true, 1 and 6 are in the same group
```
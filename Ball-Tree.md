### Construction
| Fields | Description |
|----|----|
| points | Array of points |
| leaf_size | Set the leaf size of the tree |
| dimension | (Optional) Set the dimension of the points. If not specified, it will choose the dimension of the points. You can set dimension lower than the actual dimension of the points |

### Methods

| Method | Description |
|----|----|
| `get(target, k)` | Return k-th nearest points to the target in priority queue |

### Examples

```javascript
const { BallTree } = noobjs;

let x = [
  [1, 2, 1],
  [2, 3, 1],
  [3, 7, 0],
  [2, 4, 0],
  [3, 0, 1],
  [6, 5, 1],
];

const tree = new BallTree({
  points: x,
  dimension: 2,  // ignore the 3rd dimension
  leaf_size: 8,
})

tree.get([1, 1], 3);
// [ { distance: 2.23606797749979, point: [ 3, 0, 1 ] },
//   { distance: 1,                point: [ 1, 2, 1 ] },
//   { distance: 2.23606797749979, point: [ 2, 3, 1 ] },
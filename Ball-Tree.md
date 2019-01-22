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
  [1, 2, { name: "Phnom Penh" }],
  [2, 3, { name: "Siem Reap" }],
  [3, 7, { name: "New York" }],
  [2, 4, { name: "Bangkok" }],
  [3, 0, { name: "London" }],
  [6, 5, { name: "Tokyo" }],
];

// Setting dimension to 2 to ignore the 3rd dimension
// since it is just an associated data, not an actual
// dimension.
const tree = new BallTree({
  points: x,
  dimension: 2,
  leaf_size: 8,
})

tree.get([1, 1], 3);
// [ { distance: 2.23606797749979, point: [ 3, 0, { name: "London"     } ] },
//   { distance: 1,                point: [ 1, 2, { name: "Phnom Penh" } ] },
//   { distance: 2.23606797749979, point: [ 2, 3, { name: "Siem Reap"  } ] },
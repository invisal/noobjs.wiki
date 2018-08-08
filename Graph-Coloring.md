### Application Examples

Divide the students into groups such that no student in the group are friend to each other. We want to minimize the number of group as well.

| Student | Friends |
| --- | --- |
| A | B, C, G |
| B | A, C, E, F |
| C | A, B |
| D | E, F |
| E | B, D, F |
| F | B, D, E, H |
| G | A, H |
| H | F, G |

```javascript
var { Graph } = noobjs;

var friends = new Graph();
var a = friends.create_node('A');
var b = friends.create_node('B');
var c = friends.create_node('C');
var d = friends.create_node('D');
var e = friends.create_node('E');
var f = friends.create_node('F');
var g = friends.create_node('G');
var h = friends.create_node('H');

friends.connect(a, b);
friends.connect(a, c);
friends.connect(a, g);
friends.connect(b, c);
friends.connect(b, e);
friends.connect(b, f);
friends.connect(d, e);
friends.connect(d, f);
friends.connect(e, f);
friends.connect(f, h);
friends.connect(g, h);

friends.color();
console.log(friends.nodes());

// [ GraphNode {graph: Graph, id: 0, obj: "A", color: 1},
//   GraphNode {graph: Graph, id: 1, obj: "B", color: 0},
//   GraphNode {graph: Graph, id: 2, obj: "C", color: 2},
//   GraphNode {graph: Graph, id: 3, obj: "D", color: 0},
//   GraphNode {graph: Graph, id: 4, obj: "E", color: 2},
//   GraphNode {graph: Graph, id: 5, obj: "F", color: 1},
//   GraphNode {graph: Graph, id: 6, obj: "G", color: 0},
//   GraphNode {graph: Graph, id: 7, obj: "H", color: 2} ]
```

We can divide the group into three group as follow:
```
Group 1: B, D, G
Group 2: A, F
Group 3: C, E, H
```
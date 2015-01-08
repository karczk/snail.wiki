# snail.js
Library for generating nodes to the diagram in the shape of a snail. Snail.js just computes coordinates, nothing more. Use any other library to plot data, like for example D3.js.

### Demo
Try out the demo, which is located in the "demo" folder.

![chart](https://raw.githubusercontent.com/karczk/snail/master/demo/demo.png)

### How to use it
- Import script
```
<script type="text/javascript" src="snail.js"></script>
```
- Create nodes using snail.js
```
var nodes = snail.Generate({ 
    data: [{ value: 100, name: "first" }, { value: 70, name: "second" }], // etc.
    clockwise: false,
    startPosition: "right",
    positiveCoordinates: true,
    valueSelector: function(element) {
        return element.value;
    }
});
```

### API
snail is a global object (window.snail). It provides Generate() method to produce nodes.

#### Input (options)
Generate() method takes object with following properties

| Name    | Type    | Default | Description |
|:---|:---|:---|:---|
| data  | string or array   | - (required)    | json or array of objects, must be already sorted: from largest to smallest |
| dataType  | string | "auto"  | Options: "json": data will be converted to object, and first property value will be used as array; "object": array of objects; "auto": automatic format recognition (json / object) |
| clockwise | boolean | false | Direction of nodes generation |
| startPosition | string | "right" | Second node position. First node is always at the center. Options: "top", "right", "bottom", "left" |
| positiveCoordinates | boolean | false | First node is always at the center (0,0). Part of the node can be on negative coordinates, as well as other nodes. Options: true - all coordinates will be changed to be on positive coordinates (this also applies to radii of circles), false - default coordinates, can be negative. |
| valueSelector | function | function(x) { return x.value; } | Function to retrieve object value, should returns number |

#### Output
Generate() method returns object with following properties:

| Name    | Type    | Default | Description |
|:---|:---|:---|:---|
| dataToPlot | array   | [] | Array of nodes, each node has properties: x, y, r, data (original object); node is a kind of wrapper on original object |
| dimensions | object   | (0,0,0,0) | Object with properties: minX, maxX, minY, maxY |

### Performance
Typical chart contains 50-100 nodes. This type of graph is not suitable for a large number of nodes (more than 100-200), because of readability.

| Number of nodes | Generation time |
|---:|---:|
|      100 |   5 ms |
|    1 000 |  14 ms |
|   10 000 |  50 ms |

### Issues
The current algorithm is very simple. It is correct for the data, when there are no significant differences for the next values. For example: 800, 600, 450, ..., 280, 250... is ok. 800, 600, 450 ..., 280, 1, 0.9, 0.85 is not ok - almost for sure something will be wrong. On that situation, there is a lot of boundary conditions.

### Dependencies, browser support
FF, Chrome or IE9.

### Algorithm
1. The first node is always at the center (0, 0).
1. Second node is on declared position (input parameters).
1. Next nodes is computed using 3 nodes: central node, next to central node, last node.
1. Using nodes from the point number 3, intersections are computed. These points must be filtered, because only one is valid.
1. On each iteration, central node can be different.

Problematic part is filtering and positioning of the current central node.

### Plans, roadmap
There is no specific plans.... I wrote this library just for fun. At the end, I added some friendly API and published it. Perhaps the algorithm will be improved, but I cannot promise anything.
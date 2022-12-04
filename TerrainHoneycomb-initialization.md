After the generation of the hydrology, the next key step in this terrain generation process is the division of the land into cells per §5.1 of Geneveaux et al. The edges of these cells are important, as many of them form elevated ridges that divide adjacent rivers and watersheds. With the hydrology, these edges define the overall shape of the terrain. The function `TerrainHoneycombFunctions.initializeTerrainHoneycomb()` partitions the land into cells centered around the river nodes, and then processes the edges of these cells, gathering important details about them, as well as truncating them according to the shoreline.

# Voronoi partition

The first step is to partition the land into cells. This is done using the Scipy library.

The list of input points is assembled based on the full list of river nodes from the TerrainHydrology. Since the order is unchanged, the index of an input point corresponds to the index of a river node, and therefore the index of an input point corresponds to the ID of a river node. Note that it is necessary to add 4 extra points at the corners of the whole area to ensure that there aren't cell edges that go out to infinity.

The `Voronoi` represents the resulting partition with a set of lists. It is important to understand how it represents the partition, as many elements of the logic refer to it. Some of these lists contain points, some of them contain indexes to things in other lists, and some of them have lists that contain indexes to things in other lists. See [the Scipy documentation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.Voronoi.html) for reference, and maybe try it yourself, as it is confusing.

# Processing edges

The next step is to process all the cells and their edges. This is done cell-by cell.

As an example, consider the following cell from a Voronoi partition:

![regular-cell](https://user-images.githubusercontent.com/13468523/205506618-992a34e2-f18e-4c6a-b271-8129f3c3b8b8.png)

This is a visual representation of a state would work out to something like this. Note that dictionaries are used instead of lists for convenience:

```
edgeIDs = [78,40,20,32,83,93]

ridge_points = { 83: [64,4], 93: [64,6], 78: [64,65], 40: [64,20], 20: [64,13], 32: [64,95] }
vertices = { 16: [61.4,-98.4], 57: [81.1,-127.2], 52: [122.0,-126.7], 46: [140.5,-97.6], 23: [119.1,-65.0], 31: [83.8,-63.9] }
ridge_vertices = { 83: [16, 57], 93: [57, 52], 78: [52, 46], 40: [46, 23], 20: [23, 31], 32: [31, 16] }
```

## Chaining the edges together.

First, the edges of a cell, and their vertices, are put in order. This allows them to be thought of as being chained together, as the first vertex of each edge is the last vertex of the previous edge. This makes the subsequent logic a bit easier.

To do this, a single ridge is picked. The order of vertices in `ridge_vertices` is arranged to ensure that whichever vertex is more clockwise comes first. Then, the other edges are chained together. The edge that comes next is whichever one contains the last vertex of this edge. Its vertices are arranged so that its first vertex is the last vertex of this edge. This is repeated for all of the cell's edges.

## Processing edges

Now that the edges of the cell have been put in order, it is time to process them. This is done with a stack of recursive functions. Each function will examine an edge, process it if it can, and decide which function to call next.

### `processRidge()`

This is the function that is called first. At least the first vertex must be on land, which is why `orderEdges()` ensures that the list of edges meets this condition.

If the edge that it has been asked to process is situated entirely on land, then it will process the edge itself. Then it will call `processRidge()` to process the next edge.

If the edge that it has been asked to process is _not_ situated entirely on land---that is, its second vertex is in the sea, then it will _not_ process the edge itself. Instead, it will call `terminateRidgeAndStartShore()` to process the edge.

### `terminateRidgeAndStartShore()`

### `processShoreSegment()`

### `terminateShoreAndStartRidge()`

First, consider the case of a regular cell that is situated entirely on land, as depicted in the figure above. We have edges 20, 32, 83, 93, 78, and 40. The number of an edge is its index in `ridge_vertices` and `ridge_points`.
After the generation of the hydrology, the next key step in this terrain generation process is the division of the land into cells per §5.1 of Geneveaux et al. The edges of these cells are important, as many of them form elevated ridges that divide adjacent rivers and watersheds. With the hydrology, these edges define the overall shape of the terrain. The function `TerrainHoneycombFunctions.initializeTerrainHoneycomb()` partitions the land into cells centered around the river nodes, and then processes the edges of these cells, gathering important details about them, as well as truncating them according to the shoreline.

# Voronoi partition

The first step is to partition the land into cells. This is done using the Scipy library.

The list of input points is assembled based on the full list of river nodes from the TerrainHydrology. Since the order is unchanged, the index of an input point corresponds to the index of a river node, and therefore the index of an input point corresponds to the ID of a river node. Note that it is necessary to add 4 extra points at the corners of the whole area to ensure that there aren't cell edges that go out to infinity.

The `Voronoi` represents the resulting partition with a set of lists. Some of them contain points, some of them contain indexes to things in other lists, and some of them have lists that contain indexes to things in other lists. See [the Scipy documentation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.spatial.Voronoi.html) for reference, and maybe try it yourself, as it is confusing.

# Processing edges
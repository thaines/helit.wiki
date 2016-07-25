# Line Graph

## Overview
### Line Graph

The key data structure used to contain handwriting - an arbitrary graph of lines with attached information, including texture coordinates, line details (radius, density, weight) and tags/splits to break it up into individual glyphs, labelled with the letters they represent.

Includes most of the core functionality of the handwriting project, and can do rather a lot. This includes cutting out segments (glyphs), applying homographies, distorting ligatures, multiple feature vector calculation methods and plenty of other stuff. Also has the all of the tests required to quickly query which part a user clicked on and which bit is visible, to support both rendering and interacting in a GUI.

If you are reading readme.txt then you can generate documentation by running make_doc.py


Contains the following key files:

`line_graph.py` - Provides the LineGraph object, that being the point of this module. Will compile it if required.


`test.py` - A bit of unit testing.


`readme.txt` - This file, which is included in the html documentation.

`make_doc.py` - Builds the html documentation.


---

## Classes

### LineGraph(object)
Provides a graph, with 2D coordinates attached, so it can be visualised and interacted with in terms of nearest point/intersection/region. Each vertex has a location, radius and density attached, and they are connected together by edges. Uses a winged half-edge structure. Includes the ability to tag locations with text strings, split edges (Without actually splitting them - it can be undone.) and link otherwise disparate parts. Edge splits define subgraphs, which can be extracted to get another LineGraph, getting all tags etc. Links back to the original LineGraph are included. File i/o is also supported, alongside the ability to build a line graph from various sources and smooth it as needed, plus lots of other capabilities.

`add_link(?)`
    Given 4 or 5 parameters - (index of edge a, t value of edge a, index of edge b, t value of edge b [, tag string]). It creates a link that links the two locations, with an optional tag. Note that if the tag is not defined the link will be followed when growing segments.

`add_split(?)`
    Given the index of an edge and a t value adds a split at that point.

`add_tag(?)`
    Given the index of an edge, a t value  and a string adds a tag at that point.

`adjacent(?)`
    Given a segment index this returns a list of adjacent segments, as tuples (seg #, edge #, t). If there are multiple adjacencies with a segment then they are all included, and seg # can be repeated. Tagged links are also included as adjacencies, except they get a longer tuple: (seg #, in seg edge #, in seg t, tag, other seg edge #, other seg t).

`as_dict(?)`
    Returns a dictionary of numpy arrays that represents the state of the LineGraph - the same format that the ply2 i/o library uses.

`between(?)`
    Given a location, as an edge index then a t value along that edge this returns the tags its between as two tuples within another: ((before distance, before text, before edge, before t), (after distance, after text, after edge, after t)) - before distance how far you have to travel along the graph to get to the closest tag, before text is the string of the closest tag in the negative t direction, before edge its edge and before t its position on that edge. after is the same again except going in the positive t direction. Internally it actually uses a depth first search, so be warned that it can be very slow. Can return None instead of a tuple for an entry if their are no tags in a given direction. Will follow links, counting them as length 0. Note that this method does predispose a valid segmentation. A third optional parameter, which defaults to 1024.0, is a distance limit - it will stop recursing after this depth to avoid infinite loops (side effect of inefficient implimentation)

`blend(?)`
    Given another LineGraph this adjusts both this and the others vertex positions and radii such that they overlap. In addition to the other LineGraph you also provide a list of tuples: (this index, weight, other index), each being vertices to match, with weight indicating the bias of linear interpolation - 0.0 for the this index position, 1.0 for the other index position. These match tuples must be provided for all vertices that don't have 2 edges, so the weight can be blended along the edges linking them. The weight values of the LineGraphs are set by the provided and interpolated weights, with this being one minus those of other. A further optional parameter allows you to control the interpolation - False for linear, True for biased with a cosine curve, which produces a softer change in perceived velocity.

`chain_feature(?)`
    Given a bin count (Defaults to 8) returns a feature vector (Length related to bin count, currently 4*) that represents the line graph, under the assumption that it is a chain, with the vertices in sequence. A second optional parameter multiplies all the radii before their inclusion in the feature vector, so you can account for different width impliments. Third optional parameter does density.

`chains(?)`
    Returns a list of lists, where each inner list is the indices of vertices that form a chain of vertices, without any branches (The vertex at the start and end will be branches of some kind, unless its a loop.).

`clear(?)`
    Empties the object, deleting all information and setting it to contain no edges/vertices etc.

`features(?)`
    Calculates features for every vertex in the line graph - returns an array <# vertices> X <feature vector length> - it can potentially be quite large. Based on a random walk of the line graph from each starting point, and the probability of the relationship between the destination and origin - the feature is a histogram over the quantised space of relationships with the sqrt trick applied. The feature vector and its length depends on the parameters of the request: (dir_travel = 4.0 - The distance traveled to assign an orientation along a chain; travel_max = 32.0 - Maximum distance to travel along the line graph for the random walk; travel_bins = 4 - Number of bins to use for travel distance; travel_ratio = 0.75 - How much smaller the one nearer distance bin is than its neigbour, so that the bins are smaller nearer the origin; pos_bins = 3 - Number of bins to split relative position in; pos_ratio = 0.75 - Same as travel_ratio, but for the relative position; radius_bins = 2 - Number of bins to use for the radius difference; density_bins = 2 - Number of bins to use for the density difference; rec_depth = 12 - If it hits this many junctions, such that it has to search down all paths of each it swicthes from diffusion (perfect answer) to an actual random walk (answer with error) to save on computation. Note that 2^rec_depth is the number of potential branches explored, for each path leaving from the current vertex.).

`from_dict(?)`
    Replaces the current contents with a line graph loaded from a dictionary in the style generated by the as_dict method. This is of course what the ply2 loader will provide.

`from_many(?)`
    Merges together an arbitrary number of LineGraphs into one LineGraph, applying homographies to each individual LineGraph as it is merged. You provide a list of arguments containing both homographies (3x3 numpy arrays) and LineGraphs. Homographies are multiplied together as they appear, and then used by the first LineGraph to follow them. Each time a LineGraph is seen all homographies are removed and the transformation starts again, from the identity. If homographies are not provided then it uses the identity. Can be used as a copy constructor.

`from_mask(?)`
    Replaces the contents of the object by extracting vertices/edges using 8-way connectivity in a mask (A 2D numpy array). You can optionally provide radius, density and weight arrays after the mask.

`from_path(?)`
    Given another line graph and two vertices in that line graph this works out the shortest path between them and copies everything on that path. End result is a chain rather than a graph, which is useful, for instance, for the blend method, as other shapes can be a problem for it. Does not copy splits/tags/links over, as any given tag could appear on the culled or not culled geometry. Returns the indices of the passed in vertices in the new structure as a tuple (v1, v2)

`from_segment(?)`
    Given a LineGraph that has a valid segmentation and an integer to select a segment - this fills in this LineGraph with just that segment. Must not be the same LineGraph as the source. origin indices for the vertices and edges will be recorded. Returns a list of tuples indicating the cuts that have been made, and the vertices introduced as a result: (vertex #, segment # for the other side.).

`from_vertices(?)`
    Given a line graph and a list of vertices in that line graph sets this line graph to the vertices and all edges that connect them. The order of the vertices in the list defines the order in the output. Splits, tags and links are not copied over.

`get_bounds(?)`
    Returns the bounds of the line graph, taking into account the radii of the lines - e.g. the region you have to draw to see it all. Return is the tuple (min_x, max_x, min_y, max_y). If you provide a segment index it will return the bounding box of that segment, though note that this is a slow operation, whilst bounds for everything is a simple lookup. Will return None if bounds are not defined.

`get_edge(?)`
    Given the index of an edge returns a tuple of infomation about it: (from vertex_index, to vertex index, list of tags/splits, each as a tuple (t, string if it is a tag, None if it is a split), None if it is not paired, or a tuple of (edge index, t) for its partner if it is paired with another split/tag, index of edge in origin LineGraph, or None if no origin.)

`get_point(?)`
    Given an edge index and a t value returns the details of that point, a tuple: (x, y, u, v, w, radius, density, weight). Note that radius, density and weight are all subject to linear interpolation.

`get_segment(?)`
    Given an edge and t value returns the segment integer that is assigned to it. If the segmentation is not valid it is recalculated.

`get_segs(?)`
    Returns a numpy array, indexed by vertex number, that gives the segment index the given vertex is in. Note that a lone vertex, with no connected edges, will have a negative number assigned, as segments are only assigned to edges.

`get_splits(?)`
    Returns a list of all splits in the LineGraph if no parameters are provided, or if an integer is provided all splits for a specific segment, including those that delinate it. An error will be thrown if the segments have not been calculated when a segment number is provided. This also includes links without tags. Returns a list of tuples - each split gets: (edge #, t, dir), whilst each link gets: (edge # 1, t 1, edge # 2, t 2). For a split dir is the direction along the edge of the segment - -1 if the segment is in the negative direction, 1 if its in the positive direction, 0.0 if both sides belong to the segment.

`get_tags(?)`
    Returns a list of all tags in the LineGraph if no parameters are provided, or if an integer is provided all tags for a specific segment. An error will be thrown if the segments have not been calculated when a segment number is provided. Note that this does not include the splits, but does include tagged links, though not bare links. Each tag is represented as a tuple, for normal tags its (tag string, edge index, t), for tagged links its (tag string, edge index 1, t 1, edge index 2, t 2). In segment mode the tagged link might have one end outside the segment.

`get_tails(?)`
    Returns a list of the indices of the vertices that only have one edge, i.e. the ends of lines.

`get_vertex(?)`
    Given the index of a vertex returns a tuple of infomation about it: (x, y, u, v, w, radius, density, weight, index of vertex in origin LineGraph, or None if no origin.)

`intersect(?)`
    Given 4 floating point values, representing the start and end points of a line segment, this intersects it with the edges in the line graph, and returns all intersections. Return is a tuple, where each entry is an intersection. Each intersection is represented as a 3-tuple - an edge index, a t-value for where on that edge the intersection occurs and finally a t-value for the provided line segment.

`intersect_links(?)`
    Given 4 floating point values, representing the start and end points of a line segment, this intersects it with the links in the line graph, and returns all intersections. Return is a list, where each entry is an intersection. Each intersection is represented as a 7-tuple: (t value for input line, edge of link start, t value of link start, edge of link end, t value of link end, t value for point along link of intersection, tag of link, or None if it does not exist.)

`merge(?)`
    Given two segment indices this removes all splits that directly seperate them, returning how many splits it has returned. If the return is greater than 0 then the segmentation will be marked as invalid.

`morph_to(?)`
    Given another line graph, a list of vertices in it and a weight parameter this morphs the current line graph to the given one, assuming the vertices in this line graph form a linear chain, as do the list of vertices in the other line graph. Basically it is designed to work with the chains and from_vertices methods. Chains don't have to be the same length, and the third parameter, the weight, defaults to 1, for 100% morphed.

`nearest(?)`
    Given 2 floating point values x and y this returns the closest point in the line graph to this coordinate. The return is (distance, edge index, t value), or None if you have been silly enough to call this on a graph with no edges.

`pos(?)`
    Returns an array [vertex, {0=x, 1=y}] - the position of every vertex in the data structure. You can optionally pass in a 3x3 homography, which will be applied to the vertices before they are returned.

`rem(?)`
    Given the index of an edge and a t value this removes the closest entity, be it split, tag or a link.

`scale(?)`
    Allows you to scale the radius (1st parameter) and density (2nd parameter) by an arbitrary multipland.

`segment(?)`
    Segments the line graph, assigning an (arbitrary) integer to every location, such that connected locations have the same integer. Connections are created by the edges obviously, but splits will break the flow, and links without tags will connect otherwise disparate areas. This segmentation is automatically invalidated if a split/tag/link is added/removed, and added if it is needed by another method call (That does not take segments as a parameter.), so typically you would not call this method directly. There is absolutly no guarantee of consistancy between segmentations after a change of splits/tags/links.

`smooth(?)`
    Smooths the positions, radii, density and weights of all vertices that have precisly two neighbours. A simple interpolation with the average of the neighbours parameters. Two optional parameters: The first is a strength, from 0 to 1, of each iteration, the second how many iterations to do. They both default to 1.

`transform(?)`
    Given a homography, as a 3x3 numpy matrix (float or double), this applies it to the LineGraph. Note that by default it does not adjust the radius parameter - if you want this pass True as its second parameter.

`vertex_stats(?)`
    Returns a 4-tuple: (Number of vertices with no edges, number of vertices with 1 edge, number of vertices with 2 edges, number of vertices with 3 or more edges.

`vertex_to_edges(?)`
    Given the index of a vertex returns a list of edge indices that are connected to it. The indices are actually tuples (index, False if the edge starts at the vertex, True if it ends at the vertex.).

`within(?)`
    Given 4 floating point values (min x, max x, min y, max y) this returns all the edges within that region. Return value is a tuple of slices, where the edges indexed by each slice constitute the set.

`edge_count` = Number of edges in the graph.

`segments` = Number of segments that have been assigned to the graph - they will be indexed using the natural numbers less than this. If no segmentation exists this will be negative.

`vertex_count` = Number of vertices in the graph.
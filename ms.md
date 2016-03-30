# Mean Shift

## Overview
### Mean Shift

Primarily provides a mean shift implementation, but also includes kernel density estimation and subspace constrained mean shift using the same object, such that they are all using the same underlying density estimate. Has support for multiplication, such that this can be used as the message in particle filtering/nonparametric belief propagation. Includes multiple spatial indexing schemes and kernel types, including one for directional data (Von-Mises Fisher distribution). Clustering is supported, with a choice of cluster intersection tests, as well as the ability to interpret exemplar indexing dimensions of the data matrix as extra features, so it can handle the traditional image segmentation scenario.

If you are reading readme.txt then you can generate documentation by running make_doc.py
Note that this module includes a setup.py that allows you to package/install it (The dependency on utils is only for the tests and automatic compilation if you have not installed it - it is not required.)
It is strongly recommended that you look through the various test* files to see examples of how to use the system.

Pay particular attention to info.py, which queries and returns all the various options for things such as kernel type and spatial acceleration structures - it is in effect further runtime generated documentation, plus a good test the module is working.


Contains the following key files:

`ms.py` - The file a user imports - provides a single class - MeanShift.


`info.py` - File that iterates and prints out information on all the modular components of the system. The html generated docs include the same information, as make_doc includes the same code.


`test_*.py` - Many test scripts.


`readme.txt` - This file, which is included in the html documentation.

`make_doc.py` - Builds the html documentation.

`setup.py` - Allows you to create a package/build/install this module.


---

## Kernels
discrete

A discrete kernel - it rounds every value it sees to the nearest integer and treates each integer as a discrete value. The system is not designed for this use case, and doing this is horribly inefficient, but its still valuable because you can use this with the Composite kernel and combine it with one or more continuous distributions. Will happily work where each dimension is a different discrete variable, and behaves itself if given negative values. Note that if you provide data that is on the integer you will get data out that is on teh integer, but if you provide data that needs rounding (e.g. discretising a continuous variable and setting the scale to get the desired number of bins, which would be relly weird given this system allows you to handle that properlly.) then the outputs of the system, e.g. draw will also need rounding. Certain operations don't make sense with this kernel, most noticably mean shift! Others might be a rather bad idea, like calculating KL divergance or multiplication - its really only good for probability calculation and drawing, at least until I figure out how to make it behave with other system.

Kernel does not require configuring


uniform

Provides a uniform kernel - all points within the unit hypersphere get a positive constant weight, all of those outside it get zero.

Kernel does not require configuring


triangular

Provides a linear kernel - linear falloff from the centre of the unit hypersphere, to reach 0 at the edge.

Kernel does not require configuring


epanechnikov

Provides a kernel with a squared falloff, such that it hits 0 at the edge of the hyper-sphere. Probably the fastest to calculate other than the uniform kernel, and probably the best choice for a finite kernel.

Kernel does not require configuring


cosine

Kernel based on the cosine function, such that it hits zero at the edge of the unit hyper-sphere. Probably the smoothest of the kernels that have a hard edge beyond which they are zero; expensive to compute however.

Kernel does not require configuring


gaussian

Standard Gaussian kernel; for range considers 1.5 standard deviations to be low quality, 3.5 to be high quality. More often than not the best choice, but very expensive and involves approximation.

Kernel does not require configuring


cauchy

Uses the Cauchy distribution pdf on distance from the origin in the hypersphere. A fatter distribution than the Gaussian due to its long tails. Requires very large ranges, making is quite expensive in practise, but its good at avoiding being overconfident.

Kernel does not require configuring


logistic

Uses the Logistic distribution pdf on distance from the origin in the hypersphere. An alternative to the Cauchy, and even more computationally intensive. To understand which bell distribution to choose (Gaussian, Cauchy or Logistic) consider the behaviour of multiplying two distributions when only the tails overlap. If that doesn't matter then you might as well go Gaussian, as its computationally cheaper.

Kernel does not require configuring


fisher

A kernel for dealing with directional data, using the von-Mises Fisher distribution as a kernel (Fisher is technically 3 dimensions only, but I like short names! - this will do anything from 2 dimensions upwards. Dimensions is the embeding space, as in the length of the unit vector, to match the rest of the system - the degrees of freedom is one less.). Requires that all feature vectors be on the unit-hypersphere (does not check this - gigo), plus it uses the alpha parameter provided to the kernel as the concentration parameter of the distribution. Be careful with the merge_range parameter when using this kernel - unlike the other kernels it won't default to anything sensible, and will have to be manually set.

Specified as fisher(alpha), e.g. fisher(10), where alpha is the concentration parameter. Can optionally include a letter immediatly after the alpha value - either 'a' to force approximate mode or 'c' to force correct mode, e.g. 'fisher(64.0a)'. Note that this is generally not a good idea - the approximation breaks down for low concentration and the correct approach numerically explodes for high concentration - the default behaviour automatically takes this into account and selects the right one.


mirror_fisher

A kernel for dealing with directional data where a 180 degree rotation is meaningless; one specific use case is for rotations expressed with unit quaternions. It wraps the Fisher distribution such that it is an even mixture of two of them - one with the correct unit vector, one with its negation. All other behaviours and requirements are basically the same as a Fisher distribution however.

Specified as mirror_fisher(alpha), e.g. mirror_fisher(10), where alpha is the concentration parameter used for both of the von-Mises Fisher distributions. Same as fisher you can immediatly postcede the concentration with 'a' to force it to be approximate or 'c' to force it to be correct.


composite

Allows you to use different kernels on different features, by specifying a list of kernels and how many dimensions each child kernel applies to. For instance, you could have a Gaussian on the first three features then a Fisher on the last three features. Note that this assumes that the number of dims in the data matches the number specificed in the kernel - if this is not the case brown stuff will interact with the spining blades of cooling.

Configured with a comma seperated list of kernel specifications, where any kernel can be used; each kernel is proceded by the  number of features/dimensions it covers then a colon before giving the actual kernel spec. For example: composite(3:gaussian,3:fisher(48.0)) to have a Gaussian kernel on the first three dimensions then a Fisher kernel on the last three.

---

## Spatial Indexing Structures
brute_force

Does nothing - for every calculation all items in the data matrix will be considered. Only crazy people use this.


iter_dual

Limits the values to consider by using the dual dimensions in the data matrix, as for each of them a search range can be calculated to include all within the bound. Within the region defined its brute force however - if the dual dimensions don't limit the data enough it might make more sense to use a different structure. If there are no dual dimensions it ends up equivalent to brute force. Its typical use is when doing mean shift on images.


kd_tree

A standard kd-tree on the feature vectors - best choice if the data has no dual dimensions.

---

## Cluster Convergence Detection Methods (balls)
list

Simple linked list of hyper-spheres, with brute force search.


hash

Uses spatial hashing, recording each sphere at all possible grid cells that a hyper-sphere can appear at. Hashing is quite sophisticated, using the philox 4x32 algorithm and cuckoo hashing - the within query is crazy fast, as prefered.

---

## Converters
noop
code = .

external dimensions = 1

internal dimensions = 1

No operation - simply transfers across a single floating point value without modification.


delete
code = x

external dimensions = 1

internal dimensions = 0

Marks a feature as not to be transferred into the internal system, hence deleting it. Probable use case is if feeding multiple MeanShift objects from a single data matrix, with different subsets of features.


angle
code = A

external dimensions = 1

internal dimensions = 2

Converts an input angle, in radians, into a 2D unit vector that represents the angle - 0 goes to (1, 0). Typically you would then put a directional distribution on this unit vector.


radial
code = r

external dimensions = 2

internal dimensions = 2

Takes as input 2 values - [angle in radians, radius] which it converts into a (x, y) coordinate, onto which you would put a standard spatial kernel, such as a Gaussian.


spherical_angle
code = S

external dimensions = 2

internal dimensions = 3

Given two values - the angle in the x/y plane (0 is along the x axis) and then the angle off of that plane towards the z axis; all radians. It converts them into an unit 3D vector, which is the representation used by the directional distributions. Can be used with longitude then latitude if you assume that the z axis punctures the poles.


spherical_coord
code = s

external dimensions = 3

internal dimensions = 3

Given three values - the angle in the x/y plane (0 is along the x axis) and then the angle off of that plane towards the z axis (both radians) then finally a radius. It converts them into a 3D vector, for which a standard spatial distribution can be applied.


angle_axis
code = V

external dimensions = 3

internal dimensions = 4

Converts a rotation provided to the system using the right handed angle axis representation where the length of the vector is the angle in radians into a unit quaternion (versor), which is the right kind of object to put a (assuming path doesn't matter) mirrored directional distribution over.


euler
code = E

external dimensions = 3

internal dimensions = 4

Converts a 3-vector of euler angles (radians) with the storage order being x-y-z, whilst the rotations are applied in the reverse of that, as in z-y-x. The conversion is into a unit quaternion (versor) which represents the rotation, for which a (typically mirrored) directional kernel makes sense.

---

## Classes

### MeanShift(MeanShift, object)
An object implimenting mean shift; also includes kernel density estimation and subspace constrained mean shift using the same object, such that they are all using the same underlying density estimate. Has multiplication capabilities, such that you can multiply density estimates to get a further density estimate. Includes multiple spatial indexing schemes and kernel types, including ones for directional data. Clustering is supported, with a choice of cluster intersection tests, as well as the ability to interpret exemplar indexing dimensions of the data matrix as extra features, so it can handle the traditional image segmentation scenario. Note that it pretends to be a readonly list, from which you can get copies of each feature vector (len(self) will return self.exemplars()). Note that you must set the kernel after setting the data in some cases, so that the kernel knows the correct number of dimensions it needs to support.

`assign_cluster(?)`
    After the cluster method has been called this can be called with a single feature vector. It will then return the index of the cluster to which it has been assigned, noting that this will map to the mode array returned by the cluster method. In the event it does not map to a pre-existing cluster it will return a negative integer - this usually means it is so far from the provided data that the kernel does not include any samples.

`assign_clusters(?)`
    After the cluster method has been called this can be called with a data matrix. It will then return the indices of the clusters to which each feature vector has been assigned, as a 1D numpy array, noting that this will map to the mode array returned by the cluster method. In the event any entry does not map to a pre-existing cluster it will return a negative integer for it - this usually means it is so far from the provided data that the kernel does not include any samples.

`balls(?)`
    Returns a list of ball indexing techneques - this is the structure used when clustering to represent the hyper-sphere around the mode that defines a cluster in terms of merging distance.

`best_mode(self)`
    Calculates all the modes of the contained data (from a mean shift clustering), then the probability of each mode - returns the mode with the highest probability. A conveniance function basically, typically used for robust estimation problems.

`bootstrap(?)`
    Does a bootstrap draw from the samples - essentially the same as draws but assuming a Dirac delta function for the kernel. You provide the number of draws; it returns an array, <# draws>X<# features>. Makes use of the contained Philox RNG.

`cluster(?)`
    Clusters the exemplars provided by the data matrix - returns a two tuple (data matrix of all the modes in the dataset, indexed [mode, feature], A matrix of integers, indicating which mode each one has been assigned to by indexing the mode array. Indexing of this array is identical to the provided data matrix, with any feature dimensions removed.). The clustering is replaced each time this is called - do not expect cluster indices to remain consistant after calling this.

`cluster_on(?)`
    Acts like cluster, but instead of clustering the contained data it clusters the exemplars provided as a data matrix (only parameter) on the surface of the contained data. This can be thought of as calling the modes method on the provided data matrix and then merging modes that are sufficiently close together to obtain a set of clusters. It returns the same output as cluster, specifically a two tuple: (data matrix of all the modes on the dataset that are represented within the given exemplars, indexed [mode, feature], A matrix of integers, matching the number of provided exemplars, indicating which mode they landed in.). Note that if a provided exemplar is too far away from the given data it will form a cluster where it started; the provided exemplars only interact via cluster merging and are not included in the KDE for which modes are being found. Mode numbers will not match anything else, either other calls to this or calls to cluster.

`converter(?)`
    Given the code for a converter this returns None if its not recognised or a dictionary: {'code' : The code used to select it, single character string., 'name' : Name, provided for documentation purposes - no real use., 'description' : A human-consumable text description of the converter., 'external' : How many features it expects the external representation to have (as provided in the data matrix)., 'internal' : How many features it provides to the actual kernel - the scale and kernel itself match up with this.}.

`converters(?)`
    Returns a list of converters that can be passed into the set_data method, as their single-character code strings. The converter method allows you to get details.

`copy_all(?)`
    Copies everything from another mean shift object except for the data structure - kernel, spatial, balls and all exposed parameters. Faster than doing things manually, including the sharing of caches - if you are making lots of MeanShift objects with the same parameters it is strongly recomended to use this.

`copy_kernel(?)`
    Given another MeanShift object this copies the settings from it. This is highly recomended when speed matters and you have lots of kernels, as it copies pointers to the internal configuration object and reference counts - for objects with complex configurations this can be an order of magnitude faster. It can also save a lot of memory, via shared caches.

`copy_scale(?)`
    Given another MeanShift object this copies its scale parameters - a touch faster than using get then set as it avoids an intermediate numpy array.

`draw(?)`
    Allows you to draw from the distribution represented by the kernel density estimate. Returns a vector and makes use of the internal RNG.

`draws(?)`
    Allows you to draw from the distribution represented by the kernel density estimate. Same as draw except it returns a matrix - you provide a single argument of how many draws to make. Returns an array, <# draws>X<# features> and makes use of the internal RNG.

`entropy(?)`
    Calculates and returns an approximation of the entropy of the distribution represented by this object. As it uses the samples contained within its accuracy will improve with the number of them, much like for the rest of the system. Uses the natural logarithm, so the return is measured in nats. Has one optional parameter - a limit on how many exemplars to use, which will make it take a bootstrap draw from the exemplars and calculate the entropy from that, rather using all exemplars. This makes it more noisy, but can save a lot of computation.

`exemplars(?)`
    Returns how many exemplars are in the hallucinated data matrix.

`features(?)`
    Returns how many features are in the hallucinated data matrix, before any conversion is applied.

`features_internal(?)`
    Returns how many features are in the hallucinated data matrix as seen internally after any conversion filters have been applied. This is the length required of a scale vector.

`fetch_dm(?)`
    Returns a new numpy ndarray, of float32 type to be indexed [exemplar, feature], regardless of what was provided to the set_data method. Basically a predicatable version of get_dm that hides weirdness. Note that the order is the same as if you were to use the numpy flatten() method on the data matrix, if you extracted one feature at a time first.

`fetch_weight(?)`
    Returns a new numpy ndarray, of float32 type indexed by [exemplar] - each entry will be the weight assigned to the given exemplar, noting that if no weights are given then its just going to be a vector of ones. Partner to fetch_dm.

`get_balls(?)`
    Returns the current ball indexing structure, as a string.

`get_dim(?)`
    Returns the string that gives the meaning of each dimension, as matched to the number of dimensions in the data matrix.

`get_dm(?)`
    Returns the current data matrix, which will be some kind of numpy ndarray.

`get_kernel(?)`
    Returns the string that identifies the current kernel; for complex kernels this may be a complex string containing parameters etc.

`get_range(?)`
    Returns the range of the current kernel, taking into account the current quality value - this is how far out it searches for relevant exemplars from a point in space, eucledian distance. Note that the range is the raw internal value - you need to divide by the scale vector to get the true scale for each dimension. Provided for diagnostic purposes.

`get_scale(?)`
    Returns a copy of the scale array (Inverse bandwidth).

`get_spatial(?)`
    Returns the string that identifies the current spatial indexing structure.

`get_weight_dim(?)`
    Returns the feature vector index that provides the weight of each sample, or None if there is not one and they are all fixed to 1.

`get_weight_scale(?)`
    Returns the scalar for the weight of each sample - typically left as 1.

`hierarchy(self, low = 1.0, high = 512.0, steps = 64, callback)`
    Does a sweep of scale, exactly like scale_loo_nll (same behaviour for low and high with vector vs single value), except it clusters the data at each level and builds a hierarchy of clusters, noting which cluster at a lower level ends up in which cluster at the next level. Note that low and high are inverted before use so that they equate to the typical mean shift parameters. Return is a list indexed by level, with index 0 representing the original data (where every data point is its own segment). Each level is represented by a tuple: (modes - array of [segment, feature], parents - array of [segment], giving the index of its parent segment in the next level. None in the highest level, sizes - array of [segment] giving the total weight of all exemplars in that segment.)

`info(?)`
    A static method that is given the name of a kernel, spatial or ball. It then returns a human readable description of that entity.

`info_config(?)`
    Given the name of a kernel this returns None if the kernel does not require any configuration, or a string describing how to configure it if it does.

`kernels(?)`
    A static method that returns a list of kernel types, as strings.

`kl(?)`
    Calculates and returns an approximation of the kullback leibler divergance, of the first parameter from self - D(self||arg1). In other words, it returns the average number of extra nats for encoding draws from p if you encode them optimally under the assumption they come from the density estimate of the mean shift object given as the first parameter. Uses the samples within self and solves using them as a sample from the distribution - consequntially the constraint the the KL-divergance be positive is broken by this estimate and you can get negative values out. What to do about this is left to the user. An optional second parameter provides a clamp on how low probability calculations for arg1 values are allowed to get, to avoid divide by zero - it defaults to 1e-16. An optional third parameter switches it from using all exemplars in its estiamte to using a bootstrap draw of the given size instead - saves time at the expense of more noise in the estimate.

`link_rng(?)`
    Links this MeanShift object to use the same random number generator as the given MeanShift object, or unlinks the RNG if no argument given. Will do path shortening if you attempt to chain a bunch together. Will ignore attempts to create loops. The other MeanShift does not even have to be initialised - they don't need to share any common characteristics. Setting the rng* values of a linked MeanShift object acheives nothing.

`loo_nll(?)`
    Calculate the negative log liklihood of the model where it leaves out the sample whos probability is being calculated and then muliplies together the probability of all samples calculated independently. This can be used for model comparison, to see which is better out of several configurations, be that kernel size, kernel type etc. Takes two optional parameters: First, the lower bound on probability, to avoid outliers causing problems - defaults to 1e-16. Second, a limit on how many exemplars to use, rather than the default of using all of them (a negative value) - allows for an even more approximate calculation in considerably less time. The exemplars are drawn with uniform probability and replacement.

`manifold(?)`
    Given a feature vector and the dimensionality of the manifold projects the feature vector onto the manfold using subspace constrained mean shift. Returns an array with the same shape as the input. A further optional boolean parameter allows you to enable calculation of the hessain for every iteration (The default, True, correct algorithm), or only do it once at the start (False, incorrect but works for clean data.).

`manifolds(?)`
    Given a data matrix [exemplar, feature] and the dimensionality of the manifold projects the feature vectors onto the manfold using subspace constrained mean shift. Returns a data matrix with the same shape as the input. A further optional boolean parameter allows you to enable calculation of the hessain for every iteration (The default, True, correct algorithm), or only do it once at the start (False, incorrect but works for clean data.).

`manifolds_data(?)`
    Given the dimensionality of the manifold projects the feature vectors that are defining the density estimate onto the manfold using subspace constrained mean shift. The return value will be indexed in the same way as the provided data matrix, but without the feature dimensions, with an extra dimension at the end to index features. A further optional boolean parameter allows you to enable calculation of the hessain for every iteration (The default, True, correct algorithm), or only do it once at the start (False, incorrect but works for clean data.).

`memory(?)`
    Does the same thing as __sizeof__, except it returns a dictionary that breaks down all the byte counts that sum together to create the final value, as well as the final value. Output is {'data' : Size of contained data matrix, 'kernel' : Size of any data from the kernel (for most kernels this is 0), 'kernel_ref_count' : Data from the kernel can be shared between multiple instances - this is that count so you can amortise it if that makes sense, 'dm' : Size of data matrix information without the actual data matrix!, 'spatial' : Size of the spatial data structure, 'balls' : Size of the balls structure, 'self' : Size of just the object without all the stuff its holding pointers to, includes some internal caches, 'total' : Final output, what __sizeof__ returns.}

`mode(?)`
    Given a feature vector returns its mode as calculated using mean shift - essentially the maxima in the kernel density estimate to which you converge by climbing the gradient.

`modes(?)`
    Given a data matrix [exemplar, feature] returns a matrix of the same size, where each feature has been replaced by its mode, as calculated using mean shift.

`modes_data(?)`
    Runs mean shift on the contained data set, returning a feature vector for each data point. The return value will be indexed in the same way as the provided data matrix, but without the feature dimensions, with an extra dimension at the end to index features. Note that the resulting output will contain a lot of effective duplication, making this a very inefficient method - your better off using the cluster method.

`mult(?)`
    A static method that allows you to multiply a bunch of kernel density estimates, and draw some samples from the resulting distribution, outputing the samples into an array. The first input must be a list of MeanShift objects (At least of length 1, though if length 1 it just resamples the input), the second a numpy array for the output - it must be 2D and have the same number of columns as all the MeanShift objects have features/dims; must be float or double. Its row count is how many samples will be drawn from the distribution implied by multiplying the KDEs together. Note that the first object in the MeanShift object list gets to set the kernel - it is assumed that all further objects have the same kernel, and if thats not the case expect problems. Note that this is same structure - different scales and the same kernel with different parameters (e.g. different concentration parameter for a Fisher) is fine. Further to the first two inputs dictionary parameters it allows parameters to be set by name: {'gibbs': Number of Gibbs samples to do, noting its multiplied by the length of the multiplication list and is the number of complete passes through the state, 'mci': Number of samples to do if it has to do monte carlo integration, 'mh': Number of Metropolis-Hastings steps it will do if it has to, multiplied by the length of the multiplicand list, 'fake': Allows you to request an incorrect-but-useful result - the default of 0 is the correct output, 1 is a mode from the Gibbs sampled mixture component instead of a draw, whilst 2 is the average position of the components that made up the selected mixture component.}. Note that this method makes extensive use of the built in rng.

`prob(?)`
    Given a feature vector returns its probability, as calculated by the kernel density estimate that is defined by the data and kernel. Be warned that the return value can be zero.

`probs(?)`
    Given a data matrix returns an array (1D) containing the probability of each feature, as calculated by the kernel density estimate that is defined by the data and kernel. Be warned that the return values can include zeros, but you can provide an optional second parameter which will clamp no output value to be lower than it.

`reset(?)`
    Changing the contents of the numpy array that contains the samples wrapped by a MeanShift object will break things, potentially even causing a crash. However, you can change the contents of the array then call this - it will reset all data structures that are built on assumptions about the numpy array. Note that this only works for changing the contents - resizing it will not do anything as the MeanShift object will still have a pointer to the original.

`scale_loo_nll(self, low = 0.01, high = 2.0, steps = 64, callback, prob_limit = 1e-06, sample_limit)`
    Does a sweep of the scale, from low to high, on a logarithmic scale with the given number of steps. Sets the scale to the one with the lowest loo_nll score. If low/high are provided as multipliers then these are multipliers of the silverman scale; otherwise they can by arbitrary vectors. After the main parameters there is callback, for reporting progress, prob_limit and sample_limit, which are passed though to loo_nll and control outlier robustness and a sub-sampling speed optimisation respectivly.

`scale_loo_nll_array(self, choices, callback, prob_limit = 1e-06, sample_limit)`
    Given an array of MS objects this copies in the configuration of each object in turn into this object and finds the one that minimises the leave one out error. Quite simple really - mostly for use in cases when the kernel type doesn't support scale in the usual way, i.e. the directional kernels. For copying across it uses a call to copy_all and a call to copy_scale, which between them get near as everything. Note that the array of choices will need some dummy data set, so the system knows the number of dimensions. After the main parameters there is callback, for reporting progress, prob_limit and sample_limit, which are passed though to loo_nll and control outlier robustness and a sub-sampling speed optimisation respectivly.

`scale_scott(?)`
    Alternative to scale_silverman - assumptions are very similar and it is hence similarly crap - would recomend against this, though maybe prefered to Silverman.

`scale_silverman(?)`
    Sets the scale for the current data using Silverman's rule of thumb, generalised to multidimensional data (Multidimensional version often attributed to Wand & Jones.). Note that this is assuming you are using Gaussian kernels and that the samples have been drawn from a Gaussian - if these asumptions are valid you should probably just fit a Gaussian in the first place, if they are not you should not use this method. Basically, do not use!

`set_balls(?)`
    Sets the current ball indexing structure, as identified by a string.

`set_data(?)`
    Sets the data matrix, which defines the probability distribution via a kernel density estimate that everything is using. The data matrix is used directly, so it should not be modified during use as it could break the data structures created to accelerate question answering (unless you call reset after modification). First parameter is a numpy matrix (Any normal numerical type), the second a string with its length matching the number of dimensions of the matrix. The characters in the string define the meaning of each dimension: 'd' (data) - changing the index into this dimension changes which exemplar you are indexing; 'f' (feature) - changing the index into this dimension changes which feature you are indexing; 'b' (both) - same as d, except it also contributes an item to the feature vector, which is essentially the position in that dimension (used on the dimensions of an image for instance, to include pixel position in the feature vector). The system unwraps all data indices and all feature indices in row major order to hallucinate a standard data matrix, with all 'both' features at the start of the feature vector. Note that calling this resets scale. A third optional parameter sets an index into the original feature vector (Including the dual dimensions, so you can use one of them to provide weight) that is to be the weight of the feature vector - this effectivly reduces the length of the feature vector, as used by all other methods, by one. A fourth optional parameter can provide conversion codes, for a conversion provided after weight extraction but before scaling and the kernel is applied, so you can hallucinate the data is in a different format that is more amenable to a pdf being applied. Most common use is angles, which need to be converted into vectors for the directional kernels to make sense. The conversion is applied for all inputs and outputs so you only have to worry about the conversion when setting up scale and the kernel. There are static methods to query the conversion options.

`set_kernel(?)`
    Sets the current kernel, as identified by a string. For complex kernels this will probably need to include extra information - e.g. the fisher kernel is given as fisher(alpha) where alpha is a floating point concentration parameter. Note that some kernels (e.g. fisher) take into account the number of features in the data when set - in such cases you must set the kernel type after calling set_data (An error will be thrown if set_data was never called).

`set_scale(?)`
    Given two parameters. First is an array indexed by feature to get a multiplier that is applied before the kernel (Which is always of radius 1, or some approximation of.) is considered - effectivly an inverse bandwidth in kernel density estimation terms or the inverse standard deviation if you are using the Gaussian kernel. Second is an optional scale for the weight assigned to each feature vector via the set_data method (In the event that no weight is assigned this parameter is the weight of each feature vector, as the default is 1). Scaling occurs after conversion, so the provided vector may not match the number of true features.

`set_spatial(?)`
    Sets the current spatial indexing structure, as identified by a string.

`spatials(?)`
    A static method that returns a list of spatial indexing structures you can use, as strings.

`stats(?)`
    Returns some basic stats about the data set - (mean, standard deviation). These are per channel and for the internaly seen features, after conversion.

`weight(?)`
    Returns the total weight of the included data, taking into account the weight channel if provided.

`epsilon` = For convergance detection - when the step size is smaller than this it stops.

`ident_dist` = If two exemplars are found at any point to have a distance less than this from each other whilst clustering it is assumed they will go to the same destination, saving computation.

`iter_cap` = Maximum number of iterations to do before stopping, a hard limit on computation.

`link` = Allows you to access the linked MeanShift object from which its getting its random number generator, None if its using its own rng0..rng3 values.

`merge_check_step` = When clustering this controls how many mean shift iterations it does between checking for convergance - simply a tradeoff between wasting time doing mean shift when it has already converged and doing proximity checks for convergance. Should only affect runtime.

`merge_range` = Controls how close two mean shift locations have to be to be merged in the clustering method.

`quality` = Value between 0 and 1, inclusive - for kernel types that have an infinite domain this controls how much of that domain to use for the calculations - 0 for lowest quality, 1 for the highest quality. (Ignored by kernel types that have a finite kernel.) In the gaussian case it is equivalent of 1 sd for quality 0, 3 sd for quality 1; the other kernels are comparable.

`rng0` = Lets you set the random number generators position index - defaults to 0. Position 0 - the highest 32 bits.

`rng1` = Lets you set the random number generators position index - defaults to 0. Position 1.

`rng2` = Lets you set the random number generators position index - defaults to 0. Position 2.

`rng3` = Lets you set the random number generators position index - defaults to 0. Position 3 - the lowest 32 bits.

`spatial_param` = A parameter passed through to the spatial data structure. Currently only used by the kd tree spatial, as the minimum dimension range that it will split - it defaults to 0.1, which almost switches this off. (There is also a depth limit and 8 node per leaf limit)
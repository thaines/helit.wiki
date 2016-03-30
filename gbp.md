# Gaussian belief propagation

## Overview
### Gaussian Belief Propagation

Simple linear solver that has an interface that proves convenient for certain problems. Allows you to construct an arbitrary graph of univariate Gaussian random variables. For each node you can specify a unary term, as a Gaussian over its value. For each edge a pairwise term, as a Gaussian over the offset between them and/or a simple precision between them. It outputs the marginals for each node, the means of which happen to also be the maximum likelihood assignment. Note that the entire system is implemented in terms of precision, which is defined as the inverse of the variance, or the inverse of the standard deviation squared.

It additionally includes a linear solver for symmetric ax=b problems, more as a demonstration than code you would actually use as it only makes sense for sparse problems, and yet does not utilise a sparse matrix class! If your problem is a chain then you're solving a Kalman smoothing problem (or filtering, if you incrementally grow the model and only request the marginal of the last value each time! That's efficient to do btw.). Also contains a script to remove curl from a normal map - good for texture preparation.

This is an implementation of the core technique I used in the paper 'Integrating Stereo with Shape-from-Shading derived Orientation Information', by T. S.F. Haines and R. C. Wilson, but I was not the first to use it. Originally, I implemented it in C++, the code of which is in my PhD code repository - this version is improved and with a Python interface. This reimplementation was done for the paper 'My Text in Your Handwriting', by T. S. F. Haines, O. Mac Aodha and G. J. Brostow.

I did add TRW-S in addition to BP when writing this code - out of curiosity to see if it makes any kind of difference. TRW-S definitely converges faster, which is not surprising. The interesting bit is that for solving linear equations it can solve problems for which BP fails; requirements on the A matrix from Ax=b are slightly reduced in other words. I have never published this result however, as it was just an experimental observation whilst testing, which I didn't have the time to explore further.

If you are reading readme.txt then you can generate documentation by running make_doc.py
Note that this module includes a setup.py that allows you to package/install it (The dependency on utils is only for the tests and automatic compilation if you have not installed it - it is not required.) It is strongly recommended that you look through the various test_*.py files to see examples of how to use the system.


Contains the following key files:

`gbp.py` - The file a user imports: Provides a single class, GBP.

`linear.py` - Contains the symmetric ax=b solver.



`test_*.py` - Some basic test scripts; also good examples of usage.


`readme.txt` - This file, which is included in the html documentation.

`make_doc.py` - Builds the html documentation.

`setup.py` - Allows you to create a package/build/install this module.


---

## Classes

### GBP(object)
A fairly straight forward implimentation of Gaussian belief propagation, with univariate random variables for each node, with unary and pairwise terms, where pairwise terms are specified in terms of offsets with noise or precisions. Works with precision (inverse variance) throughout, so it can represent 'no information' with a value of zero (a variance of zero is supported by setting precision really high, as in infinity or higher than 1e32.). Note that for a Gaussian random field the MAP and the marginal are the same, so this is calculating both. It also has a TRW-S solver. Constructed with the number of random variables (more can be added, but thats inefficient); number of edges (factors) can change at will, and the constructor takes an optional second parameter for the block size, as in the number of new edges to allocate each time it runs out of memory.

`add(?)`
    Adds new random variables to the graph - you optionally provide the number to add, which defaults to 1. It returns the index of the first random variable, with them being contiguous so you can infer the rest. Note that this is slow, as it involves a realloc and a lot of pointer twiddlng - best avoided, and best done with large blocks at once - repeated calls with the default parameter would be stupid.

`clone(?)`
    Returns a clone of this object - everything is exactly the same, though all memory allocations will have been adjusted to be tight, rather than having spare space for future edges.

`disable(?)`
    Given array-like indexing (integer, slice, numpy array or something that can be interpreted as an array) this disables the given nodes. A disabled node effectivly does not exist for the purpose of inference, but can be easily reenabled as required. Note that disabling a node only removes its influence - it remains in the system and does generate some inefficiency (messages are still sent to it, just not sent from it) compared to not having the node at all.

`enable(?)`
    Given array-like indexing (integer, slice, numpy array or something that can be interpreted as an array) this enables the given nodes, reverting their status from being disabled if that has been done. (Nodes are enabled by default)

`pairwise(?)`
    Given three or four parameters - the first is the from node index, the second the too node index. If there are three parameters then the third is the precision between the two unary terms (in this use case you are defining a sparse Gaussian distributon to marginalise), if four parameters then it is the expected offset in the implied direction followed by the precision of that offset (in this use case your solving a linear equation of differences between random variables). Has the same amount of flexability as the unary method, except it insists that the two node index objects have the same length. This supports the negative precision insanity (well, perfectly reasonable in the three parameter case), the multiplication of pre-existing stuff etc. Also accepts a fifth parameter (can set the fourth to None if required), an exponent of the previous pdf before multiplication - it defaults to 1, which is multiplying the preexisting distribution with the new distribution provided by this call; a typical alternate value is to set it to 0 to replace the old information entirly. Also support keyword arguments: {from, to, offset, prec, prev_exp}.

`pairwise_raw(?)`
    Identical to pairwise except you provide the offset multiplied by the mean instead of just the offset - this is the internal representation and so saves a little time. In the three parameter case of providing a precision between variables it makes no difference if you call this or pairwise. The keyword arguments are: {from, to, poffset, prec, prev_exp}.

`pairwise_sd(?)`
    Identical to pairwise except it takes the standard deviation instead of the precision - a conveniance method. In the three parameter case you are again providing the standard deviation, though this is a bit weird and I can't think of an actual use case. The keyword arguments are: {from, to, offset, sd, prev_exp}.

`reset_pairwise(?)`
    Given two inputs, as indices of nodes between an edge this resets that edge to provide 'no relationship' between the nodes. Can do one edge with two integers or a set of edges with two numpy arrays. Can give one input as an integer and another as a numpy array to do a list of edges that all include the same node. Can omit the second parameter to wipe out all edges for a given node or set of nodes, or both to wipe them all up.

`reset_unary(?)`
    Given array-like indexing (integer, slice, numpy array or something that can be interpreted as an array) this resets the unary term for all of the given node indices, back to 'no information'.

`result(?)`
    Given a standard array index (integer, slice, numpy array, equiv. to numpy array) this returns the marginal of the indexed nodes, as a tuple (mean, precision), noting that as precision approaches zero the mean will arbitrarily veer towards zero, to avoid instability (Equivalent to being regularised with a really wide distribution when below an epsilon). The output can be either a tuple of floats or arrays, depending on the request. There are two optional parameters where you can provide the return arrays, to avoid it doing memory allocation - they must be the correct size and floaty, and must be arrays even if you are requesting a single variable.

`result_raw(?)`
    Identical to result(...), except it outputs the p-mean instead of the mean. The p-mean is the precision multiplied by the mean, and is the internal representation used - this allows you to avoid the regularisation that result(...) applies to low precision values (to avoid divide by zeros) and get at the raw result. Note that if the precision is sufficiently high (greater than 1e32) to be considered as infinity then the pmean is replaced by the mean - its an internal hack to support infinite precision values.

`result_sd(?)`
    Identical to result(...), except it outputs standard deviation instead of precision - a conveniance method. Note that it can output a standard deviation of infinity, indicating a precision of zero.

`solve(?)`
    Synonym for a default solver, specifically the solve_bp method.

`solve_bp(?)`
    Solves the model using BP. Optionally given three parameters - the iteration cap, the epsilon and the momentum, which default to 1024, 1e-6 and 0.1 respectivly. Returns how many iterations have been performed.

`solve_trws(?)`
    Solves the model, using TRW-S. Optionally given two parameters - the iteration cap and the epsilon, which default to 1024 and 1e-6 respectivly. Returns how many iterations have been performed.

`unary(?)`
    Given three parameters - the node indices, then the means and then the precision values (inverse variance/inverse squared standard deviation). It then updates the nodes by multiplying the unary term already in the node with the given, noting that this is a set for a node that has not yet had unary called on it/been reset. For the node indicies it accepts an integer, a slice, a numpy array or something that can be converted into a numpy array. For the mean and precision it accepts either floats or a numpy array, noting that if an array is too small it will be accessed modulus the number of nodes provided. Note that it accepts negative precision, which allows you to divide through rather than multiply - can be used to remove previously provided information for instance. Also accepts a fourth parameter, an exponent of the previous pdf before multiplication - it defaults to 1, which is multiplying the preexisting distribution with the new distribution provided by this call; a typical alternate value is to set it to 0 to replace the old information entirly. Also support keyword arguments: {index, mean, prec, prev_exp}. Supports infinity as the precision value, for when you want a delta distribution.

`unary_raw(?)`
    Identical to unary, except you pass in the precision multiplied by the mean instead of just the mean (other arguments remain the same) - this is the actual internal representation, and so saves a multiplication (maybe a division) if you already have that. The keyword arguments are: {index, pmean, prec, prev_exp}. Support for infinite precision is a bit weird - you can pass it in, but if precision is infinite then you provide the mean, not the p-mean.

`unary_sd(?)`
    Identical to unary, except you pass in the normal mean and standard deviation (other arguments remain the same). A conveniance interface. The keyword arguments are: {index, mean, sd, prev_exp}. A sd of zero means infinite precision, which will be handled correctly.

`block_size` = Number of edges worth of memory to allocate each time it runs out of space for more. Can be editted whenever you want, but will only affect future allocations.

`edge_count` = Number of edges in the graph

`last_delta` = Change of parameters that occured in the last iteration - the value compared to epsilon to decide if its converged.

`node_count` = Number of nodes in the graph
# Delta-Dual Hierarchical Dirichlet Processes

## Overview
### Delta-Dual Hierarchical Dirichlet Processes

An extension of DHDP, which is published in the paper 'Delta-Dual Hierarchical Dirichlet Processes: A pragmatic abnormal behaviour detector' by T. S. F. Haines and T. Xiang. A lot of code was copied from my DHDP implementation, so much of the interface is similar/identical. Uses scipy.weave for all the Gibbs sampling.

Files:

`ddhdp.py` - Includes everything needed to use the system.


`dp_conc.py` - Contains the values required for the concentration parameter of a DP - its prior and initial value.

`params.py` - Provides the parameters for the solver that are not specific to the problem.

`document.py` - Provides an object representing a document and the words it contains.

`corpus.py` - Contains an object to represent a Corpus - basically all the documents and a bunch of parameters to define exactly what the problem does.

`model.py` - Contains all the objects that represent a model of the data, as provided by the solvers.



`solvers.py` - Internal use file; contains the code to detect the best solver available.

`solve_shared.py` - Contains the python-side representation of the state of a Gibbs sampler.

`solve_weave.py` - Solver that uses scipy.weave.

`solve_weave_mp.py` - Multiprocess version of the scipy.weave based solver.


`ds_cpp.py` - Contains the cpp side representation of the state of a Gibbs sampler.

`ds_link_cpp.py` - Contains the code to convert between the python and cpp states.


`test_lines.py` - Simple test file, to verify that it works. Also acts as an example of usage.

`test_abnorm_lines.py` - Another test file, that tests its ability to learn topics for abnormal behaviour.


`readme.txt` - This file, which is included in the html documentation.

`make_doc.py` - Creates the html documentation.


---

## Functions

`getAlgorithm()`
Returns a text string indicating which implimentation of the fitting algorithm is being used by default, which will be the best avaliable.


## Classes

### PriorConcDP()
Contains the parameters required for the concentration parameter of a DP - specifically its Gamma prior and initial concentration value.

### Params()
Parameters for running the fitter that are universal to all fitters - basically the parameters you would typically associate with Gibbs sampling.

### Document()
Representation of a document used by the system. Consists of a list of words - each is referenced by a natural number and is associated with a count of how many of that particular word exist in the document.

### Corpus()
Contains a set of Document-s, plus parameters for the graphical models priors - everything required as input to build a model, except a Params object.

### DocSample()
Stores the sample information for a given document - the DP from which topics are drawn and which cluster it is a member of. Also calculates and stores the negative log liklihood of the document.

### Sample()
Stores a single sample drawn from the model - the topics, clusters and each document being sampled over. Stores counts and parameters required to make them into distributions, rather than final distributions. Has clonning capability.

### Model()
Simply contains a list of samples taken from the state during Gibbs iterations. Has clonning capability.

### DocModel()
A Model that just contains DocSample-s for a single document. Obviously incomplete without a full Model, this is typically used when sampling a document relative to an already trained Model, such that the topic/cluster indices will match up with the original Model. Note that if the document has enough data to justify the creation of an extra topic/cluster then that could exist with an index above the indices of the topics/clusters in the source Model.


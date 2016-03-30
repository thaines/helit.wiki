# Dirichlet Process Active Learning

## Overview
### Dirichlet process active learning

Implements the active learning algorithm from the paper
'Active Learning using Dirichlet Processes for Rare Class Discovery and Classification' by T. S. F. Haines and T. Xiang
and also a bunch of other active learning algorithms, most of which are variants.

Contains two classes - one is just a helper for estimating the concentration parameter of a Dirichlet process, the other represents a pool of entities for an active learner to select from. The pool provides many active learning methods, and is designed to interface tightly with a classifier from the p_cat module. Usage is a bit on the non-obvious side - best to look at the test code to see how to use it.

Files included:

`dp_al.py` - File that imports all parts of the system, to be imported by users.


`concentration_dp.py` - Contains ConcentrationDP, a class to assist with estimating the concentration parameter of a Dirichlet process.

`pool.py` - Contains Pool, which you fill with entities to learn from. It then provides various active learning algorithms to select which entity to give to the oracle next. Note that the user is responsible for updating the classifier and interfacing with the oracle.



`test_iris.py` - Simple visualisation of the P(wrong) algorithm.


`test_synth.py` - Simple synthetic comparison between all of the active learning algorithms. Potentially a bit misleading due to its synthetic nature.



`readme.txt` - This file, which is copied into the html documentation.


`make_doc.py` - Generates the html documentation.


---

## Classes

### Pool()
Represents a pool of entities that can be used for trainning with active learning. Simply contains the entities, their category probabilities and some arbitary identifier (For testing the identifier is often set to be the true category.). Provides active learning methods to extract the entities via various techneques based on the category probabilites. The category probabilites are a dictionary, indexed by category names, and includes 'None' as the probability of it being draw from the prior. Each term consists of P(data|category,model). The many select methods remove an item from the pool based on an active learning approach - the user is then responsible for querying the oracle for its category and updating the model accordingly. Before calling a select method you need to call update to update the probabilities associated with each entity, providing it with the current model, though you can batch things by calling update once before several select calls. The select methods return the named tuple Entity, which is (sample, prob, ident).

`methods(?)`
    Returns a list of the method names that can be passed to the select method. Read the select method to work out which they each are. p_wrong_soft is the published techneque. By default it does not include the query by comittee versions, which can be switched on using the relevent flag.

### Entity(tuple, object)
Entity(sample, nll, ident)

`count(?)`
    T.count(value) -> integer -- return number of occurrences of value

`index(?)`
    T.index(value, [start, [stop]]) -> integer -- return first index of value.
Raises ValueError if the value is not present.

### ConcentrationDP()
Represents the concentration parameter of a Dirichlet process - contains the parameters of its prior and updates its estimate as things change. The estimate is actually the mean of many Gibbs samples of the parameter.
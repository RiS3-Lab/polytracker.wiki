Here we will go over some methodologies used for finding the function mappings as show in the [Groundtruth](Groundtruth-Datasets).

## Function Mappings
For our purposes, _function mappings_ refers to finding the pairs of functions that correspond to one another. E.g., in Mosquitto, `send__auth` maps to `handle__auth`. 

### Dynamic Analysis Approaches

#### Taint Tracking
Originally, we were using PolyTracker to find which individual bytes in a message were operated on by which functions. This involved modifying PolyTracker so it could read bytes from a stream (socket) instead of a file. Ultimately, we found a more straightforward way to get the function mappings we want (below).

### Static Analysis Approaches

#### Points-to Analysis
Using the static slicer for dg, we made some modifications so that we can also output PTA information for the sliced bitcode. We take the reaching definitions for a given `struct` (e.g., `mosquitto__packet`)to find all of its assignments/uses. Given the granularity of the PTA, we can examine which _members_ of the `struct` are operated on by which functions.

### Function-to-Function Mapping
To then determine which functions map to which functions, we compare the output of two different program slices. One is the slice that contains all _parser-related_ functions (determined by our slicing criterion), and the second is a slice that contains all _constructor-related_ functions. 

From the above two slices, and their respective PTA information, we are then able to map parser function to constructor functions _via_ the `struct` member they operate on.
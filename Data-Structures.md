# Data Structures

List of data structures investigated or to be investigates
- min-priority queue (impl using binary min-heap, fibonacci heap, linear array)
## Disjoint Set

### What is it
The Disjoint-set data structure is a data structure that tracks a set of elements partitioned into a number of disjoint (non-overlapping) subsets. 

An example of disjoint-set is the concept of a Cut in regards to Spanning Trees in directed graphs. Another example of a disjoint set is a predecessor tree `π[v]` used in many depth-first search Graph algorithms. The predecessor tree produced by a depth-first search of a graph is a forest made up of disjoint trees (i.e. sets).    

### How it works (Its operations)
The Disjoint-set data structure supports two operations: Find and Union.
* **Find** accepts one argument `m`, which is an item in the data structure and finds the disjoint set to which `m` belongs
* **Union**, also called Merge, accepts two arguments, `u` and `v`. If `u` and `v` are in the same set, it does nothing, else it merges the sets of `u` and `v`.

**Resources for Disjoint Sets we found at**
[MATHBLOG | Disjoint-set data structure](https://www.mathblog.dk/disjoint-set-data-structure/)
[Wikipedia | Disjoint-set data structure](https://en.wikipedia.org/wiki/Disjoint-set_data_structure)

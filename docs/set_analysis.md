# Set Analysis Laboratory

## Core goal
Students must implement a set abstraction over integer values and reason carefully about correctness and complexity.

## Required operations
Students should implement and analyze:

- `insert(value):` `O(n)`
- `contains(value)`: `O(n)`
- `erase(value)`: ``O(n)`
- `clear()`: `O(n)`
- `size()`: `O(1)`
- `empty()`: `O(1)`
- `toVector()`: `O(n log n)`
- `equals(other)`: `O(n . m)`
- `isSubsetOf(other)`: `O(n . m)`
- `unionWith(other)`: `O(n+m . (n+m))`
- `intersectionWith(other)`: `O(n.m)`
- `difference(other)`: `O(n . m)`

## Analysis expectations
Students should explain:

- average and worst-case complexity of insert, contains, erase, and union operations;
- why duplicate prevention matters for set semantics;
- the difference between a set and a multiset;
- the cost of sorting a set’s contents when returning a vector;
- the trade-offs between array-backed and tree-backed sets;
- how hashing or balancing affects performance in practical implementations.

## Big-O focus
Students should discuss:

- insertion cost
- membership testing cost
- deletion cost
- set equality and subset testing
- union and intersection costs for two sets of size $n$ and $m$
- total cost of converting a set to a sorted vector

## Short writing prompt
In a brief paragraph, explain when a set is preferable to a vector or list, and describe how a hash-based set differs from a balanced-tree set in both performance and guarantees.

The Set stores uniquq integers in an unsorted std::vectore<int>. Uniqueness is applied at insertion: insert calls a private helper containsInternal, which scans the vector and appends the value only if it does not extist.

All other operation uses that helper function again. tovector is the only operation where order matters. It copies the elements and sorts the copy, so callers et a sorted vector while the internal order stay untouched. The intersection and difference operations push directly into the result, becuase their inputs are already unique and a second duplicate check would be a wasted work. 

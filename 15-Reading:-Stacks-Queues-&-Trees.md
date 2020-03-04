[Home](https://github.com/petercole-401-advanced-javascript/seattle-javascript-401d34/wiki)

# 15 Reading: Stacks Queues & Trees
[source](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/Trees.html)

## Stacks

- 
## Queues

## Trees

- Trees are Nodes linked left and/or right from the __head__ by __edges__ connecting to new nodes, which in turn link left and/or right down to new nodes, the last of which are referred to as __leaves__.
- Two different methods of traversal
  - Depth first
    - Uses a call stack via recursion
    - Pre-order: root >> left >> right
    - In-order: left >> root >> right
    - Post-order: left >> right >> root
  - Breadth first
    - Uses a queue
    - Starting from the __head__, output is read left to right descending in __height__.
# Algorithm Lab

An archive of C and C++ exercises from an algorithms course I took about ten years ago. The original source files are preserved exactly as written; only their names and locations have changed.

## Browse the exercises

| Folder | Contents |
| --- | --- |
| [`sorting/`](sorting/) | Bubble sort (including an early-exit variant), counting sort, insertion sort (including a binary-search exercise), merge sort, quicksort in C and C++, selection sort, Shell sort, and linked-list sorting. |
| [`graphs/`](graphs/) | [Floyd–Warshall shortest paths](graphs/floyd_warshall.cpp), [Prim’s minimum spanning tree](graphs/prim.cpp), and [Warshall’s transitive closure](graphs/warshall_transitive_closure.cpp). |
| [`trees/`](trees/) | [Binary search tree insertion and traversal](trees/binary_search_tree_traversals.cpp). Originally named `AVL tree.cpp`, this exercise does not implement AVL balancing. |
| [`scratch/`](scratch/) | An [array-size experiment](scratch/array_size_experiment.cpp), kept as part of the archive. |

## Running an example

These are standalone exercises, not a single application. Compile one file at a time. For example, with GCC:

```sh
g++ -std=gnu++11 sorting/bubble_sort_early_exit.cpp -o /tmp/algor-bubble-sort
printf '5\n5 1 4 2 3\n' | /tmp/algor-bubble-sort
```

Some files rely on older compiler behavior or contain unfinished experiments. The archive is not intended to build as a whole.

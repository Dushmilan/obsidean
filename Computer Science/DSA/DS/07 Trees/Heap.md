# Heap

A heap is a specialized tree-based data structure that satisfies the heap property: in a **max heap**, every parent node is greater than or equal to its children; in a **min heap**, every parent is less than or equal to its children. Heaps are typically implemented as array-represented complete binary trees, enabling efficient access to the extremum element.

## The Intuition

Think of a priority queue implemented as a heap. The highest-priority element always sits at the root, ready to be extracted in O(1) time. Adding a new element or re-balancing after extraction takes O(log n) time because the heap property must be restored by "bubbling" the element up or down the tree.

## Core Operations

| Operation | Complexity | Description |
|-----------|------------|-------------|
| **Heapify** | O(n) | Convert an arbitrary array into a valid heap |
| **Insert** | O(log n) | Add a new element and restore the heap property |
| **Extract-Max / Extract-Min** | O(log n) | Remove and return the root, then restore the heap property |
| **Heap Sort** | O(n log n) | Repeatedly extract the extremum to sort the array |

## Priority Queue

A heap is the standard underlying structure for a priority queue. While a priority queue defines the *interface* (insert, peek, extract-max/min), the heap provides the *efficient implementation* with guaranteed logarithmic-time operations.

**See also:** [[05 Queues/Queues|Priority Queue discussion in Queues note]]

**Common traps:**
- Confusing binary heaps with balanced BSTs — heaps don't support arbitrary deletion or in-order traversal
- Assuming `peek` and `extract-max` are both O(1) — only `peek` is O(1); `extract` is O(log n) due to re-heapification
- Mixing up max-heap and min-heap comparators — the root always represents the extremum matching the heap type

**Takeaway:** A heap gives you O(1) access to the extremum element and O(log n) insertion/extraction, making it the go-to structure for priority-queue workloads.

## Practice (try before peeking)

<details>
<summary>Heapify an array</summary>

```python
def heapify(arr, n, i):
    largest = i
    left = 2 * i + 1
    right = 2 * i + 2

    if left < n and arr[i] < arr[left]:
        largest = left
    if right < n and arr[largest] < arr[right]:
        largest = right

    if largest != i:
        arr[i], arr[largest] = arr[largest], arr[i]
        heapify(arr, n, largest)
```
</details>

**Up:** [[07 Trees_Index]] · [[Computer-Science_Index]]
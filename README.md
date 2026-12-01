# Task 1 (T1): Doubly Linked List Removal, Pointer Invariants, & Verification

## 1. Overview & Contract
In `DoublyLinkedList.java`, the core indexed removal primitive `removeAt(int index)` was implemented. Because `removeFirst()`, `removeLast()`, and `remove(E value)` all delegate to `removeAt`, implementing this single method completes all removal behavior across the class.

### Key Contracts & Policies
* **Validation Before Mutation:** `node(index)` calls `Objects.checkIndex(index, size)` before touching any references. Any invalid index (`index < 0`, `index >= size`, or an empty list) immediately throws `IndexOutOfBoundsException` with zero partial state mutation.
* **Null & Duplicate Policy:** Null elements are rejected (`NullPointerException`). Duplicate elements are permitted; `remove(E value)` locates the first matching element using `.equals()` via `indexOf(value)` and removes it.
* **Structural Snapshots:** `forward()`, `backward()`, and `iterator()` return unmodifiable structural copies (`List.copyOf(...)`) that share element references and remain isolated from subsequent list mutations.

---

## 2. Implementation (`DoublyLinkedList.java`)

```java
    public E removeAt(int index) {
        Node<E> target = node(index);
        Node<E> predecessor = target.previous;
        Node<E> successor = target.next;

        if (predecessor == null) {
            head = successor;
        } else {
            predecessor.next = successor;
        }

        if (successor == null) {
            tail = predecessor;
        } else {
            successor.previous = predecessor;
        }

        target.previous = null;
        target.next = null;
        size--;
        return target.value;
    }
```

### Representation Invariants Preserved
* **Empty list (`size == 0`):** `head == null` and `tail == null`.
* **Non-empty list (`size > 0`):** `head.previous == null`, `tail.next == null`, and for every adjacent pair `(A, B)`, `A.next == B` if and only if `B.previous == A`.
* **Forward/Backward Symmetry:** Traversing from `head` via `next` and from `tail` via `previous` visits the exact same `size` nodes in opposite orders with no cycles.

### Complexity Analysis
* **Arbitrary Indexed Removal (`removeAt(index)`):** $O(n)$ worst-case time because `node(index)` walks from the nearer endpoint ($1 + \min(i, n - 1 - i)$ steps), followed by $O(1)$ pointer rewiring and $O(1)$ auxiliary space.
* **Endpoint Removal (`removeFirst()`, `removeLast()`):** $O(1)$ time and $O(1)$ auxiliary space.
* **Value Removal (`remove(value)`):** $O(n)$ worst-case time to scan from `head` via `indexOf(value)` and $O(1)$ auxiliary space.

---

## 3. Pointer Trace Table (Endpoint & Singleton Cases)

The table below maps `old head`, `old tail`, `predecessor`, `removed node`, and `successor` across a 3-node list `[A, B, C]` and a singleton list `[A]`:

| Removal Case | List Before | `old head` | `old tail` | `predecessor` | `removed node` | `successor` | Resulting `head` & `tail` | List After |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Middle** (`removeAt(1)`) | `[A, B, C]` | `A` | `C` | `A` | `B` | `C` | `head = A`, `tail = C` | `[A, C]` |
| **Beginning / Head** (`removeAt(0)`) | `[A, B, C]` | `A` | `C` | `null` | `A` | `B` | `head = B`, `tail = C` | `[B, C]` |
| **End / Tail** (`removeAt(2)`) | `[A, B, C]` | `A` | `C` | `B` | `C` | `null` | `head = A`, `tail = B` | `[A, B]` |
| **Singleton** (`removeAt(0)`) | `[A]` | `A` | `A` | `null` | `A` | `null` | `head = null`, `tail = null` | `[]` |

---

## 4. Middle Insertion & Inverse Removal Trace

Starting from `[A, C]`, tracing `insert(1, "B")` followed by its inverse removal `removeAt(1)`:

| Step / Operation | `head` | `tail` | `size` | Node `A` Links (`prev` / `next`) | Node `B` Links (`prev` / `next`) | Node `C` Links (`prev` / `next`) | List Sequence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **0. Initial State** | `A` | `C` | `2` | `null` / `C` | *(not allocated)* | `A` / `null` | `[A, C]` |
| **1. `insert(1, "B")`: Allocate & wire `B`** | `A` | `C` | `2` | `null` / `C` | `A` / `C` | `A` / `null` | *(mid-mutation)* |
| **2. `insert(1, "B")`: Update neighbors & `size`** | `A` | `C` | `3` | `null` / **`B`** | `A` / `C` | **`B`** / `null` | `[A, B, C]` |
| **3. `removeAt(1)`: Rewire `A` and `C`** | `A` | `C` | `3` | `null` / **`C`** | `A` / `C` | **`A`** / `null` | *(mid-mutation)* |
| **4. `removeAt(1)`: Clear `B` links & `size--`** | `A` | `C` | `2` | `null` / `C` | **`null` / `null`** | `A` / `null` | `[A, C]` |

---

## 5. Verification & Test Suite (`BaselineTest.java`)

Two JUnit Jupiter tests were added to `src/test/java/edu/cssd2101/lab05/BaselineTest.java`:
1. **`t1RemovalEndpointsDuplicatesAndSnapshots`:** Verifies empty-list exceptions (`IndexOutOfBoundsException`), first-match duplicate removal (`remove("B")`), absent-value handling (`false`), middle/head/singleton removals with `checkInvariants()` and `forward()`/`backward()` checks at every step, and snapshot/iterator isolation.
2. **`t1InvalidIndexesAndNullsPreserveState`:** Verifies `NullPointerException` on `remove(null)` and `IndexOutOfBoundsException` on negative (`-1`) or out-of-range (`size`) indexes while confirming list size, ordering, and invariants remain unchanged.

### Commands to Run & Verify (JDK 26)
```bash
# Run standard unit tests (BaselineTest)
./mvnw clean test

# Run T1 acceptance tests in StructuresTest
./mvnw -Pacceptance -Dtest=StructuresTest#list* clean test
```
## T3 – Tree Traversals

### Implementation and Design

Task 3 implements preorder, postorder, and level-order traversal
in `BinarySearchTree.java` using iterative approaches instead
of recursion.

A shared helper method, `depthFirst(boolean reverse)`, was
implemented to reduce code duplication between preorder and
postorder traversal. It uses an `ArrayDeque` as a stack to
store pending nodes.

- **Preorder (`preOrder()`):** Calls `depthFirst(false)`.
  The right child is pushed before the left child so that
  the left child is processed first due to the stack's LIFO
  behaviour, producing root-left-right order.

- **Postorder (`postOrder()`):** Calls `depthFirst(true)`.
  The left child is pushed before the right child, producing
  root-right-left order. `Collections.reverse()` reverses
  the sequence to produce left-right-root order.

- **Level-order (`levelOrder()`):** Uses an `ArrayDeque`
  as a FIFO queue. The left child is enqueued before the
  right child, allowing nodes to be visited level by level
  from left to right.

These methods do not modify the tree's nodes, links, or size,
preserving the representation invariants.

### Iterative vs. Recursive Inorder

The supplied `inOrder()` and `inOrderRecursive()` methods
both visit nodes in left-root-right order and produce the
same comparator-sorted sequence.

The iterative implementation uses an explicit stack to store
pending nodes, while the recursive implementation uses the
Java call stack.

Both approaches have O(n) time complexity. However, recursive
inorder may cause a `StackOverflowError` when the tree becomes
too deep. Iterative inorder avoids this call-stack limitation
by storing pending nodes in an explicit stack.

### Structural Snapshots

All public traversal methods return an unmodifiable structural
snapshot using `List.copyOf()`.

Changes to the tree after a traversal do not affect the
previously returned list. However, the snapshot is not a deep
copy because the individual element objects are not cloned.

### Complexity Analysis

Let:

- `n` = number of nodes in the tree
- `h` = height of the tree
- `w` = maximum width of the tree

| Traversal | Time | Pending-work space | Result space |
|---|---|---|---|
| Iterative inorder | O(n) | O(h) | O(n) |
| Recursive inorder | O(n) | O(h) | O(n) |
| Preorder | O(n) | O(h) | O(n) |
| Postorder | O(n) | O(h) | O(n) |
| Level-order | O(n) | O(w) | O(n) |

All traversals visit every node once, resulting in O(n)
time complexity.

Postorder also reverses the result in O(n) time, but its
overall time complexity remains O(n).

Depth-first traversals require O(h) pending-work space for
the stack, while level-order traversal requires O(w)
pending-work space for the queue.

All traversals require O(n) result space to store the
visited values. Creating the unmodifiable snapshot also
requires linear time and storage.

Since the BST is unbalanced, its height can reach n - 1
in the worst case.

### Expected Traversal Results

The example tree from the lab handout is:

```text
        8
       / \
      3   10
     / \    \
    1   6    14
       / \   /
      4   7 13
```

| Traversal | Expected output |
|---|---|
| Inorder | [1, 3, 4, 6, 7, 8, 10, 13, 14] |
| Preorder | [8, 3, 1, 6, 4, 7, 10, 14, 13] |
| Postorder | [1, 4, 7, 6, 3, 13, 14, 10, 8] |
| Level-order | [8, 3, 10, 1, 6, 14, 4, 7, 13] |

### Boundary Cases

- An empty tree returns an empty list for every traversal.
- A singleton tree returns a list containing its only element.
- An empty tree has a height of -1.
- A singleton tree has a height of 0.
- The example tree has a height of 3.
- Iterative and recursive inorder return identical sequences.
- Returned traversal lists cannot be structurally modified.
- Traversals do not modify the tree's structure or size.

### Testing

The focused T3 acceptance test can be executed using:

```bash
./mvnw -Pacceptance "-Dtest=StructuresTest#allTreeTraversalsAndHeight" clean test
```

The complete acceptance suite can be executed using:

```bash
./mvnw -Pacceptance clean test
```

Javadocs can be generated using:

```bash
./mvnw javadoc:javadoc
```

### Debugging and Issues Resolved

During initial testing, the level-order traversal returned:

```text
[8, 3, 1]
```

Instead of the expected result:

```text
[8, 3, 10, 1, 6, 14, 4, 7, 13]
```

This occurred because the implementation only enqueued
left children and ignored right children.

The correction was to add the following condition after
enqueueing the left child:

```java
if (current.right != null) {
    queue.add(current.right);
}
```

This ensures that both subtrees are visited while
preserving left-before-right ordering.

### Contribution

Implemented the following methods:

- `preOrder()`
- `postOrder()`
- `levelOrder()`
- `depthFirst(boolean reverse)`

The supplied iterative and recursive inorder implementations
were retained for comparison.

### References and Assistance

- CSSD2101 Lab 05 Student Handout, Sections 6–9.
- Supplied Lab 05 starter code.
- ChatGPT assistance with traversal implementation,
  debugging, complexity analysis, and documentation.

## T4 – Graph BFS and DFS Traversals

### Implementation and Design

Task 4 implements breadth-first and depth-first traversals in `DirectedGraph.java` using a unified private helper method, `traverse(V start, boolean depth)`, with `breadthFirst(V start)` calling `traverse(start, false)` and `depthFirst(V start)` calling `traverse(start, true)`.

`DirectedGraph` stores adjacency using a `LinkedHashMap<V, Set<V>>` where each vertex maps to a `LinkedHashSet` of outgoing neighbors, preserving insertion order while preventing duplicate edges.

- **Breadth-First Search (`breadthFirst(V start)`):** Uses an `ArrayDeque` as a FIFO queue (`addLast` and `removeFirst`). Vertices are marked as visited in a `HashSet` at the moment they are enqueued so a vertex is never added to the queue twice. Neighbors are inspected in insertion order.
- **Depth-First Search (`depthFirst(V start)`):** Uses the same `ArrayDeque` as a LIFO stack (`push` and `pop`). When popping a vertex, if it is already in `visited`, it is skipped; otherwise it is marked visited, added to `order`, and its unvisited neighbors are pushed onto the stack in reverse insertion order so the first inserted neighbor is popped first.

These methods do not mutate the graph's vertices, edges, or structure, returning an unmodifiable list via `List.copyOf(order)`.

### Step-by-Step Queue and Stack Trace (A, B, C, D Example)

Sample directed graph with vertices `A`, `B`, `C`, `D` and insertion-order edges `A -> B`, `A -> C`, `B -> D`, `D -> A` (cycle), starting at `A`:

**Breadth-First Search (FIFO Queue, front on left):**
- **Init:** Enqueue `A`, mark `A` visited | Queue: `[A]` | Visited: `{A}` | Order: `[]`
- **Step 1:** Dequeue `A`, add to order, enqueue `B` and `C` (mark visited) | Queue: `[B, C]` | Visited: `{A, B, C}` | Order: `[A]`
- **Step 2:** Dequeue `B`, add to order, enqueue `D` (mark visited) | Queue: `[C, D]` | Visited: `{A, B, C, D}` | Order: `[A, B]`
- **Step 3:** Dequeue `C`, add to order (no outgoing edges) | Queue: `[D]` | Visited: `{A, B, C, D}` | Order: `[A, B, C]`
- **Step 4:** Dequeue `D`, add to order (`A` already visited, skip) | Queue: `[]` | Visited: `{A, B, C, D}` | Order: `[A, B, C, D]`

**Depth-First Search (LIFO Stack, top on left):**
- **Init:** Push `A` | Stack: `[A]` | Visited: `{}` | Order: `[]`
- **Step 1:** Pop `A`, mark visited, add to order, push `C` then `B` | Stack: `[B, C]` | Visited: `{A}` | Order: `[A]`
- **Step 2:** Pop `B`, mark visited, add to order, push `D` | Stack: `[D, C]` | Visited: `{A, B}` | Order: `[A, B]`
- **Step 3:** Pop `D`, mark visited, add to order (`A` already visited, skip) | Stack: `[C]` | Visited: `{A, B, D}` | Order: `[A, B, D]`
- **Step 4:** Pop `C`, mark visited, add to order (no outgoing edges) | Stack: `[]` | Visited: `{A, B, D, C}` | Order: `[A, B, D, C]`

### Visit Order vs. Shortest Path

- **Visit Order:** A flat sequence of every reachable vertex in the order the algorithm explores them (`[A, B, C, D]` for BFS, `[A, B, D, C]` for DFS). It covers all explored branches without recording parent edges or a route to a specific destination.
- **Shortest Path:** A specific sequence of connected edges from a start vertex to a single target vertex using the fewest edges (for example, `A -> B -> D` to reach `D`).
- **Distinction:** Even though BFS discovers vertices in layers of unweighted shortest-path distance from the start, returning the visit order is not the same as returning a shortest path. Reconstructing a shortest path requires tracking parent links during search and backtracking from the target vertex to the start.

### Edge Cases & Boundary Conditions

- **Cycles and Self-Loops:** Prevented from looping infinitely by the `visited` `HashSet` (enqueue marking in BFS, pop check and mark in DFS).
- **Duplicate Edges:** Prevented by the `LinkedHashSet` adjacency collection.
- **Disconnected Vertices:** Excluded from traversal results because search only follows reachable outgoing edges from `start`.
- **Null Inputs & Absent Starts:** `Objects.requireNonNull(start)` throws `NullPointerException` for null starts, and `!edges.containsKey(start)` throws `IllegalArgumentException` for absent starts.
- **Snapshot Isolation:** `List.copyOf(order)` returns an unmodifiable list with each reachable vertex appearing once.

### Complexity Analysis

Let `V` = number of vertices and `E` = number of reachable edges:

| Traversal | Time | Frontier Space (`ArrayDeque`) | Visited & Result Space |
|---|---|---|---|
| Breadth-First Search | O(V + E) | O(V) | O(V) |
| Depth-First Search | O(V + E) | O(V) | O(V) |

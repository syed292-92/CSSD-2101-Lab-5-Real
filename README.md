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

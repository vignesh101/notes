# Data Structures and Algorithms — Comprehensive Notes

---

## Table of Contents

1. [Introduction & Complexity Analysis](#1-introduction--complexity-analysis)
2. [Arrays](#2-arrays)
3. [Strings](#3-strings)
4. [Linked Lists](#4-linked-lists)
5. [Stacks](#5-stacks)
6. [Queues](#6-queues)
7. [Hash Tables](#7-hash-tables)
8. [Trees](#8-trees)
9. [Heaps & Priority Queues](#9-heaps--priority-queues)
10. [Graphs](#10-graphs)
11. [Sorting Algorithms](#11-sorting-algorithms)
12. [Searching Algorithms](#12-searching-algorithms)
13. [Recursion & Backtracking](#13-recursion--backtracking)
14. [Divide and Conquer](#14-divide-and-conquer)
15. [Dynamic Programming](#15-dynamic-programming)
16. [Greedy Algorithms](#16-greedy-algorithms)
17. [Bit Manipulation](#17-bit-manipulation)
18. [Advanced Data Structures](#18-advanced-data-structures)
19. [String Algorithms](#19-string-algorithms)
20. [Problem-Solving Patterns & Interview Tips](#20-problem-solving-patterns--interview-tips)

---

# 1. Introduction & Complexity Analysis

## 1.1 What Are Data Structures and Algorithms?

A **data structure** is a way of organizing and storing data in memory so that it can be accessed and modified efficiently. An **algorithm** is a finite sequence of well-defined instructions to solve a problem or perform a computation.

Together, DSA forms the backbone of computer science. Every program you write uses some combination of data structures and algorithms — even a simple "Hello, World!" program uses a string (data structure) and sequential execution (algorithm).

### Why Study DSA?

- Write efficient code that scales
- Crack technical interviews at top companies
- Understand the trade-offs between different approaches
- Build better software systems

---

## 1.2 Complexity Analysis

Before choosing a data structure or algorithm, we need a way to measure and compare their efficiency. We use **asymptotic analysis** — measuring how an algorithm's resource usage grows as input size grows.

### 1.2.1 Time Complexity

Time complexity measures how the running time of an algorithm scales with input size `n`.

### 1.2.2 Space Complexity

Space complexity measures how much extra memory an algorithm uses relative to input size `n`.

---

## 1.3 Big O Notation

Big O notation describes the **worst-case** upper bound of an algorithm's growth rate. It answers: "In the worst case, how many operations does this algorithm perform?"

### Formal Definition

`f(n) = O(g(n))` means there exist constants `c > 0` and `n₀ > 0` such that `f(n) ≤ c·g(n)` for all `n ≥ n₀`.

In plain English: `f(n)` grows no faster than `g(n)`.

### Common Complexity Classes (from best to worst)

| Notation | Name | Example |
|---|---|---|
| O(1) | Constant | Array access by index |
| O(log n) | Logarithmic | Binary search |
| O(n) | Linear | Linear search |
| O(n log n) | Linearithmic | Merge sort, Heap sort |
| O(n²) | Quadratic | Bubble sort, nested loops |
| O(n³) | Cubic | Matrix multiplication (naïve) |
| O(2ⁿ) | Exponential | Fibonacci (naïve recursion) |
| O(n!) | Factorial | Permutation generation |

### Growth Rate Visualization

```
n=10:    O(1)=1, O(log n)≈3, O(n)=10, O(n log n)≈33, O(n²)=100, O(2ⁿ)=1024
n=100:   O(1)=1, O(log n)≈7, O(n)=100, O(n log n)≈664, O(n²)=10000, O(2ⁿ)=HUGE
n=1000:  O(1)=1, O(log n)≈10, O(n)=1000, O(n log n)≈9966, O(n²)=1,000,000
```

---

## 1.4 Other Asymptotic Notations

### Big Omega Ω (Lower Bound)
`f(n) = Ω(g(n))` — `f(n)` grows **at least as fast** as `g(n)`. Best-case analysis.

### Big Theta Θ (Tight Bound)
`f(n) = Θ(g(n))` — `f(n)` grows **exactly as fast** as `g(n)`. Average-case analysis.

### Little o (Strict Upper Bound)
`f(n) = o(g(n))` — `f(n)` grows **strictly slower** than `g(n)`.

---

## 1.5 Rules for Calculating Big O

### Rule 1: Drop Constants
```
O(2n) → O(n)
O(500) → O(1)
O(13n²) → O(n²)
```

### Rule 2: Drop Non-Dominant Terms
```
O(n² + n) → O(n²)
O(n + log n) → O(n)
O(n! + n³) → O(n!)
```

### Rule 3: Addition Rule (Sequential steps)
```python
def example(n):
    for i in range(n):     # O(n)
        print(i)
    for i in range(n):     # O(n)
        print(i)
# Total: O(n) + O(n) = O(2n) = O(n)
```

### Rule 4: Multiplication Rule (Nested steps)
```python
def example(n):
    for i in range(n):         # O(n)
        for j in range(n):     # O(n)
            print(i, j)
# Total: O(n) × O(n) = O(n²)
```

### Rule 5: Different Variables
```python
def example(a, b):
    for i in range(a):     # O(a)
        print(i)
    for j in range(b):     # O(b)
        print(j)
# Total: O(a + b), NOT O(n)
```

---

## 1.6 Amortized Analysis

Some operations are expensive occasionally but cheap on average. **Amortized analysis** averages the cost over a sequence of operations.

**Example: Dynamic Array (ArrayList)**
- Most `append()` operations: O(1)
- Occasional resize: O(n)
- Amortized cost: O(1) per operation

---

## 1.7 Space Complexity Examples

```python
# O(1) space — no extra memory proportional to n
def sum_array(arr):
    total = 0
    for x in arr:
        total += x
    return total

# O(n) space — creates a new array of size n
def double_array(arr):
    return [x * 2 for x in arr]

# O(n) space — call stack grows n levels deep
def factorial(n):
    if n <= 1: return 1
    return n * factorial(n - 1)
```

---

## 1.8 Best, Worst, and Average Cases

- **Best case**: minimum time/space needed (often not useful)
- **Worst case**: maximum time/space needed (most commonly analyzed)
- **Average case**: expected time/space over all inputs (requires probability analysis)

**Linear Search Example:**
- Best case: element is at index 0 → O(1)
- Worst case: element is at last index or not found → O(n)
- Average case: element is at middle on average → O(n/2) = O(n)

---

# 2. Arrays

## 2.1 What Is an Array?

An array is a **contiguous block of memory** that stores elements of the **same data type**. Elements are accessed via an integer **index** starting at 0.

```
Index:  0    1    2    3    4
Array: [10] [20] [30] [40] [50]
        ↑
   base address
```

Memory layout: if base address is `1000` and each int takes 4 bytes:
- arr[0] → address 1000
- arr[1] → address 1004
- arr[2] → address 1008
- arr[k] → address `1000 + k * 4`

This direct calculation makes **random access O(1)**.

---

## 2.2 Array Operations & Complexities

| Operation | Time Complexity | Notes |
|---|---|---|
| Access arr[i] | O(1) | Direct address calculation |
| Search (unsorted) | O(n) | Must check every element |
| Search (sorted) | O(log n) | Binary search |
| Insert at end | O(1) amortized | Dynamic array may resize |
| Insert at beginning | O(n) | Must shift all elements right |
| Insert at index i | O(n) | Must shift elements from i onward |
| Delete at end | O(1) | Just decrement size |
| Delete at beginning | O(n) | Must shift all elements left |
| Delete at index i | O(n) | Must shift elements from i onward |

---

## 2.3 Static vs Dynamic Arrays

### Static Array
- Fixed size determined at creation
- Cannot grow or shrink
- Languages: C, C++ (stack-allocated)

```c
int arr[10];  // Static array of 10 integers in C
```

### Dynamic Array
- Resizable; grows automatically when capacity is exceeded
- Uses doubling strategy: when full, allocate 2× capacity and copy
- Languages: Python list, Java ArrayList, C++ vector

```python
arr = []           # Empty dynamic array
arr.append(1)      # O(1) amortized
arr.append(2)
arr.insert(0, 99)  # O(n) — shifts elements
```

### Why Doubling Strategy Gives O(1) Amortized Append

If we double on resize:
- Insert 1 item: 1 copy
- Insert 2 items: 2 copies (resize)
- Insert 4 items: 4 copies (resize)
- Insert n items total: 1+2+4+...+n = 2n copies → O(1) per insert

---

## 2.4 Multi-Dimensional Arrays

### 2D Array (Matrix)
```python
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]
# Access: matrix[row][col]
print(matrix[1][2])  # 6

# Row-major order in memory (C/Python): row by row
# Column-major order (Fortran/MATLAB): column by column
```

### Common Matrix Operations
```python
# Traverse: O(m×n)
for row in matrix:
    for val in row:
        print(val)

# Transpose: O(m×n)
def transpose(matrix):
    rows, cols = len(matrix), len(matrix[0])
    return [[matrix[j][i] for j in range(rows)] for i in range(cols)]

# Rotate 90° clockwise: O(n²) for n×n matrix
def rotate_90_cw(matrix):
    n = len(matrix)
    # Step 1: Transpose
    for i in range(n):
        for j in range(i+1, n):
            matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]
    # Step 2: Reverse each row
    for row in matrix:
        row.reverse()
```

---

## 2.5 Key Array Algorithms

### Two Pointer Technique

Used to solve many array problems in O(n) instead of O(n²).

```python
# Check if array has a pair summing to target
def two_sum_sorted(arr, target):
    left, right = 0, len(arr) - 1
    while left < right:
        current_sum = arr[left] + arr[right]
        if current_sum == target:
            return (left, right)
        elif current_sum < target:
            left += 1
        else:
            right -= 1
    return None

# Remove duplicates from sorted array in-place
def remove_duplicates(arr):
    if not arr:
        return 0
    write = 1
    for read in range(1, len(arr)):
        if arr[read] != arr[read - 1]:
            arr[write] = arr[read]
            write += 1
    return write
```

### Sliding Window Technique

Used for problems involving contiguous subarrays or substrings.

```python
# Maximum sum subarray of size k
def max_sum_subarray(arr, k):
    window_sum = sum(arr[:k])
    max_sum = window_sum
    for i in range(k, len(arr)):
        window_sum += arr[i] - arr[i - k]
        max_sum = max(max_sum, window_sum)
    return max_sum

# Longest substring with at most k distinct characters
def longest_k_distinct(s, k):
    count = {}
    left = max_len = 0
    for right, ch in enumerate(s):
        count[ch] = count.get(ch, 0) + 1
        while len(count) > k:
            count[s[left]] -= 1
            if count[s[left]] == 0:
                del count[s[left]]
            left += 1
        max_len = max(max_len, right - left + 1)
    return max_len
```

### Prefix Sum

```python
# Build prefix sum array: O(n) preprocessing, O(1) range queries
def build_prefix(arr):
    prefix = [0] * (len(arr) + 1)
    for i, val in enumerate(arr):
        prefix[i+1] = prefix[i] + val
    return prefix

def range_sum(prefix, l, r):  # inclusive range [l, r]
    return prefix[r+1] - prefix[l]

# Usage
arr = [1, 2, 3, 4, 5]
prefix = build_prefix(arr)
print(range_sum(prefix, 1, 3))  # sum of arr[1..3] = 2+3+4 = 9
```

### Kadane's Algorithm (Maximum Subarray Sum)

```python
def max_subarray(arr):
    max_sum = current_sum = arr[0]
    for val in arr[1:]:
        current_sum = max(val, current_sum + val)
        max_sum = max(max_sum, current_sum)
    return max_sum
# Time: O(n), Space: O(1)
```

---

## 2.6 Important Array Problems

| Problem | Technique | Complexity |
|---|---|---|
| Two Sum | Hash map | O(n) |
| Best Time to Buy/Sell Stock | Single pass | O(n) |
| Contains Duplicate | Hash set | O(n) |
| Maximum Subarray | Kadane's | O(n) |
| Product of Array Except Self | Prefix/Suffix products | O(n) |
| Maximum Product Subarray | DP | O(n) |
| Find Minimum in Rotated Array | Binary search | O(log n) |
| 3Sum | Sort + Two pointers | O(n²) |
| Container With Most Water | Two pointers | O(n) |
| Trapping Rain Water | Two pointers / stack | O(n) |

---

# 3. Strings

## 3.1 String Fundamentals

A string is a sequence of characters. In most languages, strings are either:
- **Immutable** (Python, Java): operations return new strings
- **Mutable** (C, C++): characters can be changed in-place

```python
# Python string operations
s = "hello world"
s[0]          # 'h' — O(1) access
len(s)        # 11 — O(1)
s[1:5]        # 'ello' — O(k) where k = slice length
s.upper()     # 'HELLO WORLD' — O(n)
s.split(' ')  # ['hello', 'world'] — O(n)
''.join(lst)  # Join list — O(n)
```

## 3.2 String Complexity

| Operation | Time |
|---|---|
| Access s[i] | O(1) |
| Concatenation `s1 + s2` | O(n+m) |
| Substring | O(k) |
| Search/find | O(n·m) naïve, O(n) KMP |
| Comparison | O(min(n,m)) |

**Warning**: String concatenation in a loop is O(n²) in immutable languages. Use a list and `join()` instead.

```python
# BAD: O(n²)
result = ""
for char in chars:
    result += char

# GOOD: O(n)
result = "".join(chars)
```

## 3.3 Key String Techniques

### Frequency Count (Anagram Check)
```python
from collections import Counter

def is_anagram(s, t):
    return Counter(s) == Counter(t)
# Time: O(n), Space: O(1) — only 26 letters
```

### Palindrome Check
```python
def is_palindrome(s):
    left, right = 0, len(s) - 1
    while left < right:
        if s[left] != s[right]:
            return False
        left += 1
        right -= 1
    return True
# Time: O(n), Space: O(1)
```

### Longest Common Substring
```python
def lcs(s1, s2):
    m, n = len(s1), len(s2)
    dp = [[0]*(n+1) for _ in range(m+1)]
    best = 0
    for i in range(1, m+1):
        for j in range(1, n+1):
            if s1[i-1] == s2[j-1]:
                dp[i][j] = dp[i-1][j-1] + 1
                best = max(best, dp[i][j])
    return best
```

---

# 4. Linked Lists

## 4.1 What Is a Linked List?

A linked list is a linear data structure where elements (**nodes**) are stored in separate memory locations and connected via **pointers**. Unlike arrays, linked list elements are NOT contiguous in memory.

```
Singly Linked List:
[10|→] → [20|→] → [30|→] → [40|NULL]
  ↑
 head
```

Each node contains:
1. **Data** — the value stored
2. **Next pointer** — address of the next node (and `prev` in doubly linked list)

---

## 4.2 Types of Linked Lists

### Singly Linked List
Each node has one pointer (`next`) pointing to the next node.

```python
class Node:
    def __init__(self, val):
        self.val = val
        self.next = None

class SinglyLinkedList:
    def __init__(self):
        self.head = None
```

### Doubly Linked List
Each node has two pointers: `prev` and `next`.

```python
class DNode:
    def __init__(self, val):
        self.val = val
        self.prev = None
        self.next = None
```

### Circular Linked List
The last node's `next` points back to the `head` instead of `None`.

```
[10|→] → [20|→] → [30|→] → [40|→]
  ↑                              |
  └──────────────────────────────┘
```

---

## 4.3 Linked List Operations

```python
class LinkedList:
    def __init__(self):
        self.head = None

    def prepend(self, val):          # O(1)
        node = Node(val)
        node.next = self.head
        self.head = node

    def append(self, val):           # O(n)
        node = Node(val)
        if not self.head:
            self.head = node
            return
        curr = self.head
        while curr.next:
            curr = curr.next
        curr.next = node

    def delete(self, val):           # O(n)
        if not self.head:
            return
        if self.head.val == val:
            self.head = self.head.next
            return
        curr = self.head
        while curr.next:
            if curr.next.val == val:
                curr.next = curr.next.next
                return
            curr = curr.next

    def search(self, val):           # O(n)
        curr = self.head
        while curr:
            if curr.val == val:
                return True
            curr = curr.next
        return False

    def reverse(self):               # O(n)
        prev, curr = None, self.head
        while curr:
            next_node = curr.next
            curr.next = prev
            prev = curr
            curr = next_node
        self.head = prev
```

---

## 4.4 Complexity Comparison: Array vs Linked List

| Operation | Array | Linked List |
|---|---|---|
| Access by index | O(1) | O(n) |
| Search | O(n) | O(n) |
| Insert at beginning | O(n) | O(1) |
| Insert at end | O(1) amortized | O(n) singly / O(1) with tail pointer |
| Insert at middle | O(n) | O(n) to find + O(1) to insert |
| Delete at beginning | O(n) | O(1) |
| Delete at end | O(1) | O(n) singly / O(1) doubly |
| Memory overhead | Low | High (pointer storage) |
| Cache friendliness | High | Low |

---

## 4.5 Classic Linked List Problems

### Detect Cycle (Floyd's Tortoise and Hare)
```python
def has_cycle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            return True
    return False
# Time: O(n), Space: O(1)
```

### Find Middle of Linked List
```python
def find_middle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    return slow
# When loop ends, slow is at middle
```

### Merge Two Sorted Lists
```python
def merge_sorted(l1, l2):
    dummy = Node(0)
    curr = dummy
    while l1 and l2:
        if l1.val <= l2.val:
            curr.next = l1
            l1 = l1.next
        else:
            curr.next = l2
            l2 = l2.next
        curr = curr.next
    curr.next = l1 or l2
    return dummy.next
# Time: O(m+n), Space: O(1)
```

### Remove Nth Node From End
```python
def remove_nth_from_end(head, n):
    dummy = Node(0)
    dummy.next = head
    fast = slow = dummy
    for _ in range(n + 1):
        fast = fast.next
    while fast:
        fast = fast.next
        slow = slow.next
    slow.next = slow.next.next
    return dummy.next
```

### Find Start of Cycle
```python
def detect_cycle_start(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            # Move one pointer to head
            slow = head
            while slow != fast:
                slow = slow.next
                fast = fast.next
            return slow  # Start of cycle
    return None
```

---

# 5. Stacks

## 5.1 What Is a Stack?

A stack is a **Last-In, First-Out (LIFO)** data structure. Think of a stack of plates — you always add and remove from the top.

```
Push 10, 20, 30:
     [30]  ← top
     [20]
     [10]
Pop → returns 30
```

## 5.2 Stack Operations

| Operation | Description | Time |
|---|---|---|
| push(x) | Add x to top | O(1) |
| pop() | Remove and return top | O(1) |
| peek()/top() | Return top without removing | O(1) |
| is_empty() | Check if stack is empty | O(1) |
| size() | Return number of elements | O(1) |

## 5.3 Stack Implementation

### Using a List (Python)
```python
class Stack:
    def __init__(self):
        self._data = []

    def push(self, val):
        self._data.append(val)

    def pop(self):
        if self.is_empty():
            raise IndexError("Stack underflow")
        return self._data.pop()

    def peek(self):
        if self.is_empty():
            raise IndexError("Stack is empty")
        return self._data[-1]

    def is_empty(self):
        return len(self._data) == 0

    def size(self):
        return len(self._data)
```

### Using a Linked List
```python
class StackLL:
    def __init__(self):
        self.top = None
        self._size = 0

    def push(self, val):
        node = Node(val)
        node.next = self.top
        self.top = node
        self._size += 1

    def pop(self):
        if not self.top:
            raise IndexError("Stack underflow")
        val = self.top.val
        self.top = self.top.next
        self._size -= 1
        return val
```

---

## 5.4 Stack Applications

### Balanced Parentheses
```python
def is_balanced(s):
    stack = []
    mapping = {')': '(', '}': '{', ']': '['}
    for ch in s:
        if ch in '({[':
            stack.append(ch)
        elif ch in ')}]':
            if not stack or stack[-1] != mapping[ch]:
                return False
            stack.pop()
    return len(stack) == 0
```

### Evaluate Reverse Polish Notation (RPN)
```python
def eval_rpn(tokens):
    stack = []
    ops = {'+', '-', '*', '/'}
    for token in tokens:
        if token not in ops:
            stack.append(int(token))
        else:
            b, a = stack.pop(), stack.pop()
            if token == '+': stack.append(a + b)
            elif token == '-': stack.append(a - b)
            elif token == '*': stack.append(a * b)
            elif token == '/': stack.append(int(a / b))
    return stack[0]
```

### Next Greater Element
```python
def next_greater(arr):
    n = len(arr)
    result = [-1] * n
    stack = []  # stores indices
    for i in range(n):
        while stack and arr[stack[-1]] < arr[i]:
            idx = stack.pop()
            result[idx] = arr[i]
        stack.append(i)
    return result
# Time: O(n) — each element pushed/popped at most once
```

### Monotonic Stack — Largest Rectangle in Histogram
```python
def largest_rectangle(heights):
    stack = []  # indices
    max_area = 0
    heights.append(0)  # sentinel
    for i, h in enumerate(heights):
        while stack and heights[stack[-1]] > h:
            height = heights[stack.pop()]
            width = i if not stack else i - stack[-1] - 1
            max_area = max(max_area, height * width)
        stack.append(i)
    return max_area
```

---

# 6. Queues

## 6.1 What Is a Queue?

A queue is a **First-In, First-Out (FIFO)** data structure. Think of a line at a store — the first person to join is the first to be served.

```
Enqueue 10, 20, 30:
Front → [10][20][30] ← Rear
Dequeue → returns 10
```

## 6.2 Queue Operations

| Operation | Description | Time |
|---|---|---|
| enqueue(x) | Add x to rear | O(1) |
| dequeue() | Remove and return front | O(1) |
| peek()/front() | Return front without removing | O(1) |
| is_empty() | Check if empty | O(1) |

## 6.3 Queue Implementations

### Using collections.deque (Python)
```python
from collections import deque

class Queue:
    def __init__(self):
        self._data = deque()

    def enqueue(self, val):
        self._data.append(val)          # O(1)

    def dequeue(self):
        if self.is_empty():
            raise IndexError("Queue underflow")
        return self._data.popleft()     # O(1)

    def peek(self):
        return self._data[0]

    def is_empty(self):
        return len(self._data) == 0
```

### Circular Queue (Array-based)
```python
class CircularQueue:
    def __init__(self, capacity):
        self.capacity = capacity
        self.data = [None] * capacity
        self.front = self.rear = -1
        self.size = 0

    def enqueue(self, val):
        if self.size == self.capacity:
            raise Exception("Queue full")
        if self.front == -1:
            self.front = 0
        self.rear = (self.rear + 1) % self.capacity
        self.data[self.rear] = val
        self.size += 1

    def dequeue(self):
        if self.size == 0:
            raise Exception("Queue empty")
        val = self.data[self.front]
        self.front = (self.front + 1) % self.capacity
        self.size -= 1
        return val
```

---

## 6.4 Types of Queues

### Priority Queue
Elements are dequeued based on priority, not insertion order. Implemented using a **heap** (covered in Section 9).

### Double-Ended Queue (Deque)
Supports insertion and deletion from both ends in O(1).

```python
from collections import deque
dq = deque()
dq.appendleft(1)   # Add to front
dq.append(2)       # Add to rear
dq.popleft()       # Remove from front
dq.pop()           # Remove from rear
```

### Monotonic Deque — Sliding Window Maximum
```python
def sliding_window_max(arr, k):
    dq = deque()   # stores indices, decreasing order of values
    result = []
    for i in range(len(arr)):
        # Remove elements outside window
        while dq and dq[0] < i - k + 1:
            dq.popleft()
        # Remove smaller elements from back
        while dq and arr[dq[-1]] < arr[i]:
            dq.pop()
        dq.append(i)
        if i >= k - 1:
            result.append(arr[dq[0]])
    return result
# Time: O(n), Space: O(k)
```

---

# 7. Hash Tables

## 7.1 What Is a Hash Table?

A hash table (also called hash map or dictionary) is a data structure that maps **keys to values** using a **hash function**. It provides average O(1) time for insertion, deletion, and lookup.

```
Key → Hash Function → Index → Value
"name" → h("name") → 4 → "Alice"
```

## 7.2 Hash Functions

A good hash function:
1. Is deterministic (same input → same output)
2. Is fast to compute
3. Distributes keys uniformly
4. Minimizes collisions

**Simple example** (for strings):
```python
def simple_hash(key, table_size):
    total = 0
    for char in key:
        total += ord(char)
    return total % table_size
```

---

## 7.3 Collision Resolution

When two keys hash to the same index, a **collision** occurs.

### Separate Chaining
Each slot holds a linked list (or other structure) of all key-value pairs that hash there.

```
Index 0: → (key1, val1) → (key2, val2)
Index 1: → (key3, val3)
Index 2: → None
```

```python
class HashTableChaining:
    def __init__(self, size=53):
        self.size = size
        self.table = [[] for _ in range(size)]

    def _hash(self, key):
        return hash(key) % self.size

    def set(self, key, val):
        idx = self._hash(key)
        for pair in self.table[idx]:
            if pair[0] == key:
                pair[1] = val
                return
        self.table[idx].append([key, val])

    def get(self, key):
        idx = self._hash(key)
        for pair in self.table[idx]:
            if pair[0] == key:
                return pair[1]
        return None
```

### Open Addressing (Linear Probing)
When a collision occurs, find the next available slot.

```python
# Linear probing: try index+1, index+2, ...
# Quadratic probing: try index+1², index+2², ...
# Double hashing: use a second hash function for step size
```

---

## 7.4 Load Factor and Rehashing

**Load factor** = number of entries / table size

When load factor exceeds a threshold (typically 0.7–0.75), **rehashing** occurs:
1. Create a new table with ~2× size
2. Reinsert all existing entries

---

## 7.5 Hash Table Complexity

| Operation | Average | Worst Case |
|---|---|---|
| Insert | O(1) | O(n) |
| Search | O(1) | O(n) |
| Delete | O(1) | O(n) |

Worst case occurs when all keys hash to the same slot (degenerate case).

---

## 7.6 Common Hash Table Applications

```python
# 1. Frequency counting
def char_frequency(s):
    freq = {}
    for ch in s:
        freq[ch] = freq.get(ch, 0) + 1
    return freq

# 2. Two Sum
def two_sum(nums, target):
    seen = {}
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []

# 3. Group Anagrams
from collections import defaultdict
def group_anagrams(strs):
    groups = defaultdict(list)
    for s in strs:
        key = tuple(sorted(s))
        groups[key].append(s)
    return list(groups.values())

# 4. LRU Cache (using OrderedDict)
from collections import OrderedDict
class LRUCache:
    def __init__(self, capacity):
        self.cap = capacity
        self.cache = OrderedDict()

    def get(self, key):
        if key not in self.cache:
            return -1
        self.cache.move_to_end(key)
        return self.cache[key]

    def put(self, key, value):
        if key in self.cache:
            self.cache.move_to_end(key)
        self.cache[key] = value
        if len(self.cache) > self.cap:
            self.cache.popitem(last=False)
```

---

# 8. Trees

## 8.1 Tree Terminology

A tree is a hierarchical data structure consisting of nodes, where each node has a **value** and **child nodes**.

```
          1          ← root
        /   \
       2     3       ← internal nodes
      / \     \
     4   5     6    ← leaf nodes
```

| Term | Definition |
|---|---|
| Root | Topmost node (no parent) |
| Leaf | Node with no children |
| Height of node | Longest path from node to a leaf |
| Depth of node | Distance from root to node |
| Height of tree | Height of root node |
| Degree of node | Number of children |
| Edge | Connection between two nodes |
| Subtree | A node and all its descendants |
| Ancestor | Any node on path from root to a node |
| Descendant | Any node in a node's subtree |

For a tree with `n` nodes: number of edges = `n - 1`

---

## 8.2 Binary Trees

A **binary tree** is a tree where each node has **at most 2 children** (left and right).

```python
class TreeNode:
    def __init__(self, val=0):
        self.val = val
        self.left = None
        self.right = None
```

### Types of Binary Trees

| Type | Definition |
|---|---|
| Full Binary Tree | Every node has 0 or 2 children |
| Complete Binary Tree | All levels filled except possibly last, filled left to right |
| Perfect Binary Tree | All internal nodes have 2 children, all leaves at same level |
| Balanced Binary Tree | Height is O(log n) |
| Degenerate/Pathological | Every node has only one child (essentially a linked list) |

---

## 8.3 Tree Traversals

### Depth-First Search (DFS)

```python
# Inorder: Left → Root → Right
def inorder(root):
    if not root:
        return []
    return inorder(root.left) + [root.val] + inorder(root.right)

# Preorder: Root → Left → Right
def preorder(root):
    if not root:
        return []
    return [root.val] + preorder(root.left) + preorder(root.right)

# Postorder: Left → Right → Root
def postorder(root):
    if not root:
        return []
    return postorder(root.left) + postorder(root.right) + [root.val]
```

### Iterative Inorder (with Stack)
```python
def inorder_iterative(root):
    result, stack = [], []
    curr = root
    while curr or stack:
        while curr:
            stack.append(curr)
            curr = curr.left
        curr = stack.pop()
        result.append(curr.val)
        curr = curr.right
    return result
```

### Breadth-First Search (BFS / Level Order)
```python
from collections import deque

def level_order(root):
    if not root:
        return []
    result, queue = [], deque([root])
    while queue:
        level = []
        for _ in range(len(queue)):
            node = queue.popleft()
            level.append(node.val)
            if node.left:  queue.append(node.left)
            if node.right: queue.append(node.right)
        result.append(level)
    return result
```

All traversals: **Time O(n), Space O(h)** where h = tree height (O(log n) balanced, O(n) worst).

---

## 8.4 Binary Search Tree (BST)

A BST is a binary tree where for every node:
- All values in **left subtree** are **less than** node's value
- All values in **right subtree** are **greater than** node's value

```
       8
      / \
     3   10
    / \    \
   1   6    14
      / \   /
     4   7 13
```

**Key property**: Inorder traversal of BST produces sorted output!

```python
class BST:
    def __init__(self):
        self.root = None

    def insert(self, val):                      # O(h)
        self.root = self._insert(self.root, val)

    def _insert(self, node, val):
        if not node:
            return TreeNode(val)
        if val < node.val:
            node.left = self._insert(node.left, val)
        elif val > node.val:
            node.right = self._insert(node.right, val)
        return node

    def search(self, val):                      # O(h)
        node = self.root
        while node:
            if val == node.val:
                return True
            elif val < node.val:
                node = node.left
            else:
                node = node.right
        return False

    def delete(self, val):                      # O(h)
        self.root = self._delete(self.root, val)

    def _delete(self, node, val):
        if not node:
            return None
        if val < node.val:
            node.left = self._delete(node.left, val)
        elif val > node.val:
            node.right = self._delete(node.right, val)
        else:
            # Node to delete found
            if not node.left:
                return node.right
            if not node.right:
                return node.left
            # Node has two children: replace with inorder successor
            successor = node.right
            while successor.left:
                successor = successor.left
            node.val = successor.val
            node.right = self._delete(node.right, successor.val)
        return node
```

### BST Complexity

| Operation | Average (Balanced) | Worst (Degenerate) |
|---|---|---|
| Search | O(log n) | O(n) |
| Insert | O(log n) | O(n) |
| Delete | O(log n) | O(n) |

---

## 8.5 AVL Tree

An AVL tree is a **self-balancing BST** where the height difference (balance factor) between left and right subtrees is at most 1 for every node.

**Balance Factor** = height(left subtree) − height(right subtree) ∈ {-1, 0, 1}

### Rotations

When an insertion or deletion violates the balance, we perform **rotations**:

```
Right Rotation (LL case):
    z                y
   / \              / \
  y   T4   →      x   z
 / \             / \ / \
x   T3          T1 T2 T3 T4

Left Rotation (RR case): mirror of right rotation

Left-Right (LR case): Left rotate y, then right rotate z
Right-Left (RL case): Right rotate y, then left rotate z
```

AVL trees guarantee **O(log n)** for all operations.

---

## 8.6 Red-Black Tree

A red-black tree is another self-balancing BST with the following properties:
1. Every node is Red or Black
2. Root is Black
3. Every leaf (NULL) is Black
4. If a node is Red, both children are Black
5. All paths from any node to its descendant leaves contain the same number of Black nodes

Red-black trees are used in: Java TreeMap, C++ std::map, Linux kernel.

Height guarantee: at most `2 log(n+1)` → all operations O(log n).

---

## 8.7 Common Binary Tree Problems

```python
# Height of a binary tree
def height(root):
    if not root:
        return 0
    return 1 + max(height(root.left), height(root.right))

# Check if tree is balanced
def is_balanced(root):
    def check(node):
        if not node:
            return 0
        left = check(node.left)
        if left == -1:
            return -1
        right = check(node.right)
        if right == -1:
            return -1
        if abs(left - right) > 1:
            return -1
        return 1 + max(left, right)
    return check(root) != -1

# Lowest Common Ancestor
def lca(root, p, q):
    if not root or root == p or root == q:
        return root
    left = lca(root.left, p, q)
    right = lca(root.right, p, q)
    if left and right:
        return root
    return left or right

# Maximum path sum
def max_path_sum(root):
    result = [float('-inf')]
    def dfs(node):
        if not node:
            return 0
        left = max(0, dfs(node.left))
        right = max(0, dfs(node.right))
        result[0] = max(result[0], node.val + left + right)
        return node.val + max(left, right)
    dfs(root)
    return result[0]

# Serialize and deserialize a binary tree
def serialize(root):
    def dfs(node):
        if not node:
            vals.append('N')
            return
        vals.append(str(node.val))
        dfs(node.left)
        dfs(node.right)
    vals = []
    dfs(root)
    return ','.join(vals)

def deserialize(data):
    vals = iter(data.split(','))
    def dfs():
        val = next(vals)
        if val == 'N':
            return None
        node = TreeNode(int(val))
        node.left = dfs()
        node.right = dfs()
        return node
    return dfs()
```

---

## 8.8 Segment Tree

A segment tree is used for range queries (sum, min, max) with point or range updates.

```python
class SegmentTree:
    def __init__(self, arr):
        self.n = len(arr)
        self.tree = [0] * (4 * self.n)
        self._build(arr, 0, 0, self.n - 1)

    def _build(self, arr, node, start, end):
        if start == end:
            self.tree[node] = arr[start]
        else:
            mid = (start + end) // 2
            self._build(arr, 2*node+1, start, mid)
            self._build(arr, 2*node+2, mid+1, end)
            self.tree[node] = self.tree[2*node+1] + self.tree[2*node+2]

    def query(self, l, r, node=0, start=0, end=None):   # Range sum query
        if end is None:
            end = self.n - 1
        if r < start or end < l:
            return 0
        if l <= start and end <= r:
            return self.tree[node]
        mid = (start + end) // 2
        return (self.query(l, r, 2*node+1, start, mid) +
                self.query(l, r, 2*node+2, mid+1, end))
# Build: O(n), Query: O(log n), Update: O(log n)
```

---

# 9. Heaps & Priority Queues

## 9.1 What Is a Heap?

A heap is a **complete binary tree** satisfying the **heap property**:
- **Max-Heap**: Parent ≥ children (root is maximum element)
- **Min-Heap**: Parent ≤ children (root is minimum element)

```
Max-Heap:
       100
      /    \
    50      90
   /  \    /  \
  30   40 80   70
```

Heaps are typically stored in arrays (no explicit tree structure needed):
```
Index:  0    1    2    3    4    5    6
Array: [100][50] [90] [30] [40] [80] [70]

Parent of index i: (i-1) // 2
Left child of i: 2*i + 1
Right child of i: 2*i + 2
```

## 9.2 Heap Operations

```python
import heapq  # Python provides a min-heap

# Min-heap operations (Python)
h = []
heapq.heappush(h, 5)      # O(log n)
heapq.heappush(h, 3)
heapq.heappush(h, 7)
min_val = heapq.heappop(h) # O(log n) — returns 3
min_val = h[0]             # O(1) — peek without removing

# Build heap from list: O(n)
arr = [3, 1, 4, 1, 5, 9, 2, 6]
heapq.heapify(arr)

# Max-heap: negate values
max_heap = []
heapq.heappush(max_heap, -10)
heapq.heappush(max_heap, -5)
max_val = -heapq.heappop(max_heap)  # returns 10
```

## 9.3 Heap Complexity

| Operation | Time |
|---|---|
| insert (heappush) | O(log n) |
| extract-min/max (heappop) | O(log n) |
| peek (min/max) | O(1) |
| build heap (heapify) | O(n) |
| search | O(n) |

## 9.4 Manual Heap Implementation

```python
class MinHeap:
    def __init__(self):
        self.data = []

    def push(self, val):
        self.data.append(val)
        self._sift_up(len(self.data) - 1)

    def pop(self):
        if len(self.data) == 1:
            return self.data.pop()
        min_val = self.data[0]
        self.data[0] = self.data.pop()  # Move last to root
        self._sift_down(0)
        return min_val

    def _sift_up(self, i):
        parent = (i - 1) // 2
        while i > 0 and self.data[i] < self.data[parent]:
            self.data[i], self.data[parent] = self.data[parent], self.data[i]
            i = parent
            parent = (i - 1) // 2

    def _sift_down(self, i):
        n = len(self.data)
        while True:
            smallest = i
            l, r = 2*i+1, 2*i+2
            if l < n and self.data[l] < self.data[smallest]:
                smallest = l
            if r < n and self.data[r] < self.data[smallest]:
                smallest = r
            if smallest == i:
                break
            self.data[i], self.data[smallest] = self.data[smallest], self.data[i]
            i = smallest
```

## 9.5 Heap Applications

### K Largest Elements
```python
def k_largest(nums, k):
    return heapq.nlargest(k, nums)  # O(n log k)

# Manual: maintain min-heap of size k
def k_largest_manual(nums, k):
    heap = nums[:k]
    heapq.heapify(heap)
    for num in nums[k:]:
        if num > heap[0]:
            heapq.heapreplace(heap, num)
    return heap
```

### Merge K Sorted Lists
```python
def merge_k_sorted(lists):
    heap = []
    for i, lst in enumerate(lists):
        if lst:
            heapq.heappush(heap, (lst[0], i, 0))
    result = []
    while heap:
        val, list_idx, elem_idx = heapq.heappop(heap)
        result.append(val)
        next_idx = elem_idx + 1
        if next_idx < len(lists[list_idx]):
            heapq.heappush(heap, (lists[list_idx][next_idx], list_idx, next_idx))
    return result
# Time: O(n log k) where n = total elements, k = number of lists
```

### Find Median from Data Stream
```python
class MedianFinder:
    def __init__(self):
        self.lo = []  # max-heap (negate values)
        self.hi = []  # min-heap

    def add_num(self, num):
        heapq.heappush(self.lo, -num)
        heapq.heappush(self.hi, -heapq.heappop(self.lo))
        if len(self.hi) > len(self.lo):
            heapq.heappush(self.lo, -heapq.heappop(self.hi))

    def find_median(self):
        if len(self.lo) > len(self.hi):
            return -self.lo[0]
        return (-self.lo[0] + self.hi[0]) / 2
```

---

# 10. Graphs

## 10.1 What Is a Graph?

A graph is a collection of **vertices (nodes)** connected by **edges**. Graphs model relationships: social networks, roads, dependencies, internet topology, etc.

```
Undirected Graph:     Directed Graph (Digraph):
  1 — 2                 1 → 2
  |   |                 ↑   ↓
  3 — 4                 4 ← 3
```

## 10.2 Graph Terminology

| Term | Definition |
|---|---|
| Vertex/Node | A point in the graph |
| Edge | Connection between two vertices |
| Directed Graph | Edges have direction (arrows) |
| Undirected Graph | Edges are bidirectional |
| Weighted Graph | Edges have associated costs/weights |
| Degree | Number of edges incident to a vertex |
| In-degree | Number of edges pointing INTO a vertex (directed) |
| Out-degree | Number of edges pointing OUT of a vertex (directed) |
| Path | Sequence of vertices connected by edges |
| Cycle | A path that starts and ends at the same vertex |
| Connected Graph | Every vertex is reachable from every other |
| Strongly Connected | Every vertex reachable from every other (directed) |
| DAG | Directed Acyclic Graph — directed graph with no cycles |
| Tree | Connected undirected graph with no cycles |

---

## 10.3 Graph Representations

### Adjacency Matrix
- 2D array of size V×V
- `matrix[i][j] = 1` (or weight) if edge i→j exists

```python
# Undirected graph with 4 vertices
adj_matrix = [
    [0, 1, 1, 0],  # vertex 0
    [1, 0, 0, 1],  # vertex 1
    [1, 0, 0, 1],  # vertex 2
    [0, 1, 1, 0],  # vertex 3
]
# Space: O(V²)
# Edge check: O(1)
# Neighbors of v: O(V)
```

### Adjacency List
- Array of lists where `adj[v]` contains all neighbors of `v`

```python
# Same graph as adjacency list
adj_list = {
    0: [1, 2],
    1: [0, 3],
    2: [0, 3],
    3: [1, 2],
}
# Space: O(V + E)
# Edge check: O(degree(v))
# Neighbors of v: O(degree(v))
```

**When to use each:**
- Adjacency Matrix: Dense graphs, frequent edge checks
- Adjacency List: Sparse graphs, traversal-heavy operations

---

## 10.4 Breadth-First Search (BFS)

BFS explores all neighbors of a vertex before moving to the next level. Uses a **queue**.

```python
from collections import deque

def bfs(graph, start):
    visited = set([start])
    queue = deque([start])
    order = []
    while queue:
        vertex = queue.popleft()
        order.append(vertex)
        for neighbor in graph[vertex]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
    return order
# Time: O(V + E), Space: O(V)
```

**BFS Applications:**
- Shortest path in unweighted graph
- Level-order traversal
- Finding connected components
- Bipartite graph checking

### Shortest Path with BFS
```python
def shortest_path(graph, start, end):
    queue = deque([(start, [start])])
    visited = set([start])
    while queue:
        vertex, path = queue.popleft()
        if vertex == end:
            return path
        for neighbor in graph[vertex]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append((neighbor, path + [neighbor]))
    return None
```

---

## 10.5 Depth-First Search (DFS)

DFS explores as far as possible along each branch before backtracking. Uses a **stack** (implicit via recursion or explicit).

```python
def dfs_recursive(graph, vertex, visited=None):
    if visited is None:
        visited = set()
    visited.add(vertex)
    result = [vertex]
    for neighbor in graph[vertex]:
        if neighbor not in visited:
            result.extend(dfs_recursive(graph, neighbor, visited))
    return result

def dfs_iterative(graph, start):
    visited = set()
    stack = [start]
    order = []
    while stack:
        vertex = stack.pop()
        if vertex not in visited:
            visited.add(vertex)
            order.append(vertex)
            for neighbor in reversed(graph[vertex]):
                if neighbor not in visited:
                    stack.append(neighbor)
    return order
# Time: O(V + E), Space: O(V)
```

---

## 10.6 Topological Sort

Only applies to **DAGs**. Orders vertices so that for every directed edge u→v, u comes before v. Used for scheduling tasks with dependencies.

### Kahn's Algorithm (BFS-based)
```python
from collections import deque

def topological_sort_kahn(graph, num_vertices):
    in_degree = [0] * num_vertices
    for u in graph:
        for v in graph[u]:
            in_degree[v] += 1

    queue = deque([v for v in range(num_vertices) if in_degree[v] == 0])
    order = []
    while queue:
        vertex = queue.popleft()
        order.append(vertex)
        for neighbor in graph[vertex]:
            in_degree[neighbor] -= 1
            if in_degree[neighbor] == 0:
                queue.append(neighbor)

    if len(order) != num_vertices:
        raise Exception("Graph has a cycle!")
    return order
```

### DFS-based Topological Sort
```python
def topological_sort_dfs(graph, num_vertices):
    WHITE, GRAY, BLACK = 0, 1, 2
    color = [WHITE] * num_vertices
    result = []

    def dfs(v):
        color[v] = GRAY
        for neighbor in graph.get(v, []):
            if color[neighbor] == GRAY:
                raise Exception("Cycle detected!")
            if color[neighbor] == WHITE:
                dfs(neighbor)
        color[v] = BLACK
        result.append(v)

    for v in range(num_vertices):
        if color[v] == WHITE:
            dfs(v)
    return result[::-1]
```

---

## 10.7 Shortest Path Algorithms

### Dijkstra's Algorithm (Non-negative weights)

```python
import heapq

def dijkstra(graph, start):
    # graph: {vertex: [(neighbor, weight), ...]}
    dist = {v: float('inf') for v in graph}
    dist[start] = 0
    heap = [(0, start)]  # (distance, vertex)

    while heap:
        d, u = heapq.heappop(heap)
        if d > dist[u]:
            continue  # Outdated entry
        for v, w in graph[u]:
            new_dist = dist[u] + w
            if new_dist < dist[v]:
                dist[v] = new_dist
                heapq.heappush(heap, (new_dist, v))
    return dist
# Time: O((V + E) log V), Space: O(V)
```

### Bellman-Ford Algorithm (Handles negative weights)

```python
def bellman_ford(edges, num_vertices, start):
    # edges: [(u, v, weight), ...]
    dist = [float('inf')] * num_vertices
    dist[start] = 0

    for _ in range(num_vertices - 1):
        for u, v, w in edges:
            if dist[u] != float('inf') and dist[u] + w < dist[v]:
                dist[v] = dist[u] + w

    # Check for negative cycles
    for u, v, w in edges:
        if dist[u] != float('inf') and dist[u] + w < dist[v]:
            raise Exception("Negative cycle detected!")
    return dist
# Time: O(V·E), Space: O(V)
```

### Floyd-Warshall (All-pairs shortest path)

```python
def floyd_warshall(adj_matrix):
    n = len(adj_matrix)
    dist = [row[:] for row in adj_matrix]  # Deep copy

    for k in range(n):
        for i in range(n):
            for j in range(n):
                dist[i][j] = min(dist[i][j], dist[i][k] + dist[k][j])
    return dist
# Time: O(V³), Space: O(V²)
```

---

## 10.8 Minimum Spanning Tree (MST)

An MST of a connected, undirected, weighted graph is a spanning tree with **minimum total edge weight**.

### Prim's Algorithm
```python
def prims(graph, start):
    # graph: {vertex: [(neighbor, weight), ...]}
    visited = set([start])
    heap = [(w, start, v) for v, w in graph[start]]
    heapq.heapify(heap)
    mst_edges = []
    mst_cost = 0

    while heap and len(visited) < len(graph):
        w, u, v = heapq.heappop(heap)
        if v not in visited:
            visited.add(v)
            mst_edges.append((u, v, w))
            mst_cost += w
            for neighbor, weight in graph[v]:
                if neighbor not in visited:
                    heapq.heappush(heap, (weight, v, neighbor))
    return mst_edges, mst_cost
# Time: O(E log V)
```

### Kruskal's Algorithm (Uses Union-Find)
```python
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])  # Path compression
        return self.parent[x]

    def union(self, x, y):
        px, py = self.find(x), self.find(y)
        if px == py:
            return False
        if self.rank[px] < self.rank[py]:  # Union by rank
            px, py = py, px
        self.parent[py] = px
        if self.rank[px] == self.rank[py]:
            self.rank[px] += 1
        return True

def kruskals(edges, n):
    # edges: [(weight, u, v)]
    edges.sort()
    uf = UnionFind(n)
    mst = []
    for w, u, v in edges:
        if uf.union(u, v):
            mst.append((u, v, w))
            if len(mst) == n - 1:
                break
    return mst
# Time: O(E log E)
```

---

## 10.9 Union-Find (Disjoint Set Union)

Union-Find efficiently tracks connected components. Two key operations:
- `find(x)`: Which component does x belong to?
- `union(x, y)`: Merge the components of x and y

With **path compression** and **union by rank**, both operations are essentially O(1) amortized (O(α(n)) where α is the inverse Ackermann function).

**Applications:** Kruskal's MST, cycle detection, social network connectivity, percolation.

---

# 11. Sorting Algorithms

## 11.1 Overview

| Algorithm | Best | Average | Worst | Space | Stable? |
|---|---|---|---|---|---|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) | No |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | No |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) | No |
| Counting Sort | O(n+k) | O(n+k) | O(n+k) | O(k) | Yes |
| Radix Sort | O(nk) | O(nk) | O(nk) | O(n+k) | Yes |
| Tim Sort | O(n) | O(n log n) | O(n log n) | O(n) | Yes |

**Stable sort**: Preserves relative order of equal elements.

---

## 11.2 Bubble Sort

```python
def bubble_sort(arr):
    n = len(arr)
    for i in range(n):
        swapped = False
        for j in range(0, n - i - 1):
            if arr[j] > arr[j + 1]:
                arr[j], arr[j+1] = arr[j+1], arr[j]
                swapped = True
        if not swapped:  # Optimization: early exit if no swaps
            break
    return arr
```

---

## 11.3 Selection Sort

```python
def selection_sort(arr):
    n = len(arr)
    for i in range(n):
        min_idx = i
        for j in range(i + 1, n):
            if arr[j] < arr[min_idx]:
                min_idx = j
        arr[i], arr[min_idx] = arr[min_idx], arr[i]
    return arr
```

---

## 11.4 Insertion Sort

Best for nearly-sorted arrays. Used as base case in Tim Sort.

```python
def insertion_sort(arr):
    for i in range(1, len(arr)):
        key = arr[i]
        j = i - 1
        while j >= 0 and arr[j] > key:
            arr[j + 1] = arr[j]
            j -= 1
        arr[j + 1] = key
    return arr
```

---

## 11.5 Merge Sort

Divide and conquer. Guaranteed O(n log n).

```python
def merge_sort(arr):
    if len(arr) <= 1:
        return arr
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])
    return merge(left, right)

def merge(left, right):
    result = []
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1
    result.extend(left[i:])
    result.extend(right[j:])
    return result
```

---

## 11.6 Quick Sort

Average O(n log n), worst O(n²) with bad pivot. In practice fastest due to cache efficiency.

```python
def quick_sort(arr, low=0, high=None):
    if high is None:
        high = len(arr) - 1
    if low < high:
        pivot_idx = partition(arr, low, high)
        quick_sort(arr, low, pivot_idx - 1)
        quick_sort(arr, pivot_idx + 1, high)
    return arr

def partition(arr, low, high):
    pivot = arr[high]
    i = low - 1
    for j in range(low, high):
        if arr[j] <= pivot:
            i += 1
            arr[i], arr[j] = arr[j], arr[i]
    arr[i+1], arr[high] = arr[high], arr[i+1]
    return i + 1

# Randomized quicksort to avoid worst case
import random
def randomized_partition(arr, low, high):
    rand_idx = random.randint(low, high)
    arr[rand_idx], arr[high] = arr[high], arr[rand_idx]
    return partition(arr, low, high)
```

---

## 11.7 Heap Sort

```python
def heap_sort(arr):
    n = len(arr)
    # Build max-heap
    for i in range(n // 2 - 1, -1, -1):
        heapify(arr, n, i)
    # Extract elements
    for i in range(n - 1, 0, -1):
        arr[0], arr[i] = arr[i], arr[0]
        heapify(arr, i, 0)
    return arr

def heapify(arr, n, i):
    largest = i
    l, r = 2*i+1, 2*i+2
    if l < n and arr[l] > arr[largest]:
        largest = l
    if r < n and arr[r] > arr[largest]:
        largest = r
    if largest != i:
        arr[i], arr[largest] = arr[largest], arr[i]
        heapify(arr, n, largest)
```

---

## 11.8 Counting Sort

For integers in range [0, k].

```python
def counting_sort(arr, k):
    count = [0] * (k + 1)
    for num in arr:
        count[num] += 1
    # Cumulative count
    for i in range(1, k + 1):
        count[i] += count[i - 1]
    output = [0] * len(arr)
    for num in reversed(arr):  # Reversed for stability
        output[count[num] - 1] = num
        count[num] -= 1
    return output
```

---

## 11.9 Radix Sort

Sort integers digit by digit. Time: O(d·(n+k)) where d = digits, k = base.

```python
def radix_sort(arr):
    max_val = max(arr)
    exp = 1
    while max_val // exp > 0:
        counting_sort_by_digit(arr, exp)
        exp *= 10
    return arr

def counting_sort_by_digit(arr, exp):
    n = len(arr)
    output = [0] * n
    count = [0] * 10
    for num in arr:
        count[(num // exp) % 10] += 1
    for i in range(1, 10):
        count[i] += count[i - 1]
    for i in range(n - 1, -1, -1):
        digit = (arr[i] // exp) % 10
        output[count[digit] - 1] = arr[i]
        count[digit] -= 1
    for i in range(n):
        arr[i] = output[i]
```

---

# 12. Searching Algorithms

## 12.1 Linear Search

```python
def linear_search(arr, target):
    for i, val in enumerate(arr):
        if val == target:
            return i
    return -1
# Time: O(n), Space: O(1)
```

## 12.2 Binary Search

Requires **sorted** array. Each step halves the search space.

```python
def binary_search(arr, target):
    left, right = 0, len(arr) - 1
    while left <= right:
        mid = left + (right - left) // 2  # Avoids overflow
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return -1
# Time: O(log n), Space: O(1)
```

### Binary Search Variants

```python
# Find leftmost (first) occurrence
def lower_bound(arr, target):
    left, right = 0, len(arr)
    while left < right:
        mid = (left + right) // 2
        if arr[mid] < target:
            left = mid + 1
        else:
            right = mid
    return left

# Find rightmost (last) occurrence
def upper_bound(arr, target):
    left, right = 0, len(arr)
    while left < right:
        mid = (left + right) // 2
        if arr[mid] <= target:
            left = mid + 1
        else:
            right = mid
    return left - 1

# Binary search on answer (search space is not an array but a value range)
def find_min_capacity(weights, days):
    left, right = max(weights), sum(weights)
    while left < right:
        mid = (left + right) // 2
        if can_ship(weights, days, mid):
            right = mid
        else:
            left = mid + 1
    return left
```

## 12.3 Ternary Search

For finding maximum/minimum of unimodal functions.

```python
def ternary_search(f, left, right, epsilon=1e-9):
    while right - left > epsilon:
        m1 = left + (right - left) / 3
        m2 = right - (right - left) / 3
        if f(m1) < f(m2):
            left = m1
        else:
            right = m2
    return (left + right) / 2
```

---

# 13. Recursion & Backtracking

## 13.1 Recursion Fundamentals

Recursion is a technique where a function calls itself to solve a smaller version of the same problem.

Every recursive function needs:
1. **Base case**: Condition that stops recursion
2. **Recursive case**: Calls itself with a smaller/simpler input

```python
# Classic examples
def factorial(n):
    if n <= 1:       # Base case
        return 1
    return n * factorial(n - 1)  # Recursive case

def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n-1) + fibonacci(n-2)
# Warning: naive fibonacci is O(2ⁿ) — use memoization!
```

### The Call Stack

Each recursive call adds a **stack frame** to the call stack. Stack overflow occurs if recursion is too deep (typically ~1000-10000 levels in Python).

```
factorial(3)
  └─ 3 * factorial(2)
         └─ 2 * factorial(1)
                └─ returns 1
         └─ returns 2
  └─ returns 6
```

---

## 13.2 Backtracking

Backtracking is a systematic way to explore all possible solutions by building candidates incrementally and abandoning (backtracking) when a candidate cannot lead to a valid solution.

**Template:**
```python
def backtrack(state, choices):
    if is_solution(state):
        record(state)
        return
    for choice in choices:
        if is_valid(state, choice):
            make_choice(state, choice)
            backtrack(state, next_choices)
            undo_choice(state, choice)  # Backtrack!
```

### Permutations
```python
def permutations(nums):
    result = []
    def backtrack(current, remaining):
        if not remaining:
            result.append(current[:])
            return
        for i in range(len(remaining)):
            current.append(remaining[i])
            backtrack(current, remaining[:i] + remaining[i+1:])
            current.pop()
    backtrack([], nums)
    return result
# Time: O(n!), Space: O(n)
```

### Subsets (Power Set)
```python
def subsets(nums):
    result = []
    def backtrack(start, current):
        result.append(current[:])
        for i in range(start, len(nums)):
            current.append(nums[i])
            backtrack(i + 1, current)
            current.pop()
    backtrack(0, [])
    return result
# Time: O(2ⁿ), Space: O(n)
```

### N-Queens
```python
def solve_n_queens(n):
    result = []
    def backtrack(row, cols, diag1, diag2, board):
        if row == n:
            result.append([''.join(r) for r in board])
            return
        for col in range(n):
            if col in cols or (row-col) in diag1 or (row+col) in diag2:
                continue
            board[row][col] = 'Q'
            backtrack(row+1, cols|{col}, diag1|{row-col}, diag2|{row+col}, board)
            board[row][col] = '.'
    board = [['.']*n for _ in range(n)]
    backtrack(0, set(), set(), set(), board)
    return result
```

### Sudoku Solver
```python
def solve_sudoku(board):
    def is_valid(row, col, num):
        box_row, box_col = 3*(row//3), 3*(col//3)
        for i in range(9):
            if board[row][i] == num: return False
            if board[i][col] == num: return False
            if board[box_row+i//3][box_col+i%3] == num: return False
        return True

    def backtrack():
        for i in range(9):
            for j in range(9):
                if board[i][j] == '.':
                    for num in '123456789':
                        if is_valid(i, j, num):
                            board[i][j] = num
                            if backtrack():
                                return True
                            board[i][j] = '.'
                    return False
        return True
    backtrack()
```

---

# 14. Divide and Conquer

## 14.1 Strategy

Divide and conquer solves problems by:
1. **Divide**: Split into smaller subproblems
2. **Conquer**: Solve each subproblem recursively
3. **Combine**: Merge solutions

### Master Theorem

For recurrences of the form `T(n) = a·T(n/b) + f(n)`:

- If `f(n) = O(n^(log_b(a) - ε))` → `T(n) = Θ(n^log_b(a))`
- If `f(n) = Θ(n^log_b(a))` → `T(n) = Θ(n^log_b(a) · log n)`
- If `f(n) = Ω(n^(log_b(a) + ε))` → `T(n) = Θ(f(n))`

**Examples:**
- Merge Sort: T(n) = 2T(n/2) + O(n) → Θ(n log n)
- Binary Search: T(n) = T(n/2) + O(1) → Θ(log n)

---

## 14.2 Classic D&C Problems

### Count Inversions (Modified Merge Sort)
```python
def count_inversions(arr):
    if len(arr) <= 1:
        return arr, 0
    mid = len(arr) // 2
    left, lc = count_inversions(arr[:mid])
    right, rc = count_inversions(arr[mid:])
    merged, mc = merge_count(left, right)
    return merged, lc + rc + mc

def merge_count(left, right):
    result, count = [], 0
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            count += len(left) - i  # All remaining left elements are inversions
            j += 1
    result.extend(left[i:])
    result.extend(right[j:])
    return result, count
```

### Closest Pair of Points
```python
import math

def closest_pair(points):
    points.sort()
    def dist(p1, p2):
        return math.sqrt((p1[0]-p2[0])**2 + (p1[1]-p2[1])**2)

    def closest_rec(pts):
        if len(pts) <= 3:
            return min(dist(pts[i], pts[j])
                      for i in range(len(pts))
                      for j in range(i+1, len(pts)))
        mid = len(pts) // 2
        mid_x = pts[mid][0]
        d = min(closest_rec(pts[:mid]), closest_rec(pts[mid:]))
        strip = [p for p in pts if abs(p[0] - mid_x) < d]
        strip.sort(key=lambda p: p[1])
        for i in range(len(strip)):
            for j in range(i+1, min(i+8, len(strip))):
                d = min(d, dist(strip[i], strip[j]))
        return d
    return closest_rec(points)
# Time: O(n log n)
```

---

# 15. Dynamic Programming

## 15.1 What Is Dynamic Programming?

Dynamic Programming (DP) solves complex problems by:
1. Breaking them into overlapping subproblems
2. Solving each subproblem once
3. Storing results (memoization/tabulation) to avoid redundant computation

DP applies when a problem has:
- **Optimal substructure**: Optimal solution contains optimal solutions to subproblems
- **Overlapping subproblems**: Same subproblems are solved multiple times

---

## 15.2 Top-Down (Memoization) vs Bottom-Up (Tabulation)

### Top-Down (Memoization)
```python
# Fibonacci — Memoized
def fib(n, memo={}):
    if n in memo:
        return memo[n]
    if n <= 1:
        return n
    memo[n] = fib(n-1, memo) + fib(n-2, memo)
    return memo[n]
# Time: O(n), Space: O(n)
```

### Bottom-Up (Tabulation)
```python
# Fibonacci — Tabulated
def fib(n):
    if n <= 1:
        return n
    dp = [0] * (n + 1)
    dp[1] = 1
    for i in range(2, n + 1):
        dp[i] = dp[i-1] + dp[i-2]
    return dp[n]
# Space optimized:
def fib_optimized(n):
    a, b = 0, 1
    for _ in range(n):
        a, b = b, a + b
    return a
```

---

## 15.3 Classic DP Problems

### 0/1 Knapsack
```python
def knapsack(weights, values, capacity):
    n = len(weights)
    dp = [[0] * (capacity + 1) for _ in range(n + 1)]
    for i in range(1, n + 1):
        for w in range(capacity + 1):
            dp[i][w] = dp[i-1][w]  # Don't take item i
            if weights[i-1] <= w:
                dp[i][w] = max(dp[i][w],
                               dp[i-1][w-weights[i-1]] + values[i-1])
    return dp[n][capacity]
# Time: O(n·W), Space: O(n·W) — can optimize to O(W)
```

### Longest Common Subsequence (LCS)
```python
def lcs(s1, s2):
    m, n = len(s1), len(s2)
    dp = [[0]*(n+1) for _ in range(m+1)]
    for i in range(1, m+1):
        for j in range(1, n+1):
            if s1[i-1] == s2[j-1]:
                dp[i][j] = dp[i-1][j-1] + 1
            else:
                dp[i][j] = max(dp[i-1][j], dp[i][j-1])
    return dp[m][n]
# Time: O(m·n), Space: O(m·n)
```

### Longest Increasing Subsequence (LIS)
```python
# O(n²) DP
def lis_dp(nums):
    n = len(nums)
    dp = [1] * n
    for i in range(1, n):
        for j in range(i):
            if nums[j] < nums[i]:
                dp[i] = max(dp[i], dp[j] + 1)
    return max(dp)

# O(n log n) with binary search
import bisect
def lis_nlogn(nums):
    tails = []
    for num in nums:
        pos = bisect.bisect_left(tails, num)
        if pos == len(tails):
            tails.append(num)
        else:
            tails[pos] = num
    return len(tails)
```

### Edit Distance (Levenshtein)
```python
def edit_distance(s1, s2):
    m, n = len(s1), len(s2)
    dp = [[0]*(n+1) for _ in range(m+1)]
    for i in range(m+1):
        dp[i][0] = i
    for j in range(n+1):
        dp[0][j] = j
    for i in range(1, m+1):
        for j in range(1, n+1):
            if s1[i-1] == s2[j-1]:
                dp[i][j] = dp[i-1][j-1]
            else:
                dp[i][j] = 1 + min(dp[i-1][j],    # Delete
                                   dp[i][j-1],    # Insert
                                   dp[i-1][j-1])  # Replace
    return dp[m][n]
```

### Coin Change
```python
def coin_change(coins, amount):
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0
    for coin in coins:
        for x in range(coin, amount + 1):
            dp[x] = min(dp[x], dp[x - coin] + 1)
    return dp[amount] if dp[amount] != float('inf') else -1
# Time: O(amount × len(coins))
```

### Coin Change — Number of Ways
```python
def coin_change_ways(coins, amount):
    dp = [0] * (amount + 1)
    dp[0] = 1
    for coin in coins:
        for x in range(coin, amount + 1):
            dp[x] += dp[x - coin]
    return dp[amount]
```

### Matrix Chain Multiplication
```python
def matrix_chain(dims):
    n = len(dims) - 1  # Number of matrices
    dp = [[0]*n for _ in range(n)]
    for length in range(2, n+1):
        for i in range(n - length + 1):
            j = i + length - 1
            dp[i][j] = float('inf')
            for k in range(i, j):
                cost = dp[i][k] + dp[k+1][j] + dims[i]*dims[k+1]*dims[j+1]
                dp[i][j] = min(dp[i][j], cost)
    return dp[0][n-1]
```

### House Robber
```python
def rob(nums):
    if not nums: return 0
    if len(nums) == 1: return nums[0]
    prev2, prev1 = 0, 0
    for num in nums:
        prev2, prev1 = prev1, max(prev1, prev2 + num)
    return prev1
```

### Unique Paths (Grid DP)
```python
def unique_paths(m, n):
    dp = [[1]*n for _ in range(m)]
    for i in range(1, m):
        for j in range(1, n):
            dp[i][j] = dp[i-1][j] + dp[i][j-1]
    return dp[m-1][n-1]
```

### Jump Game
```python
def can_jump(nums):
    max_reach = 0
    for i, jump in enumerate(nums):
        if i > max_reach:
            return False
        max_reach = max(max_reach, i + jump)
    return True
```

---

## 15.4 DP on Strings

| Problem | Recurrence |
|---|---|
| LCS | dp[i][j] = dp[i-1][j-1]+1 if match, else max(dp[i-1][j], dp[i][j-1]) |
| Edit Distance | dp[i][j] = 0 if match, else 1 + min(delete, insert, replace) |
| Palindrome Substrings | dp[i][j] = (s[i]==s[j]) and dp[i+1][j-1] |
| Longest Palindrome Subsequence | dp[i][j] = dp[i+1][j-1]+2 if match, else max(...) |
| Word Break | dp[i] = any(dp[j] and s[j:i] in wordSet) |

---

## 15.5 DP on Trees

```python
# Maximum sum path in binary tree (revisited — classic tree DP)
# Diameter of binary tree
def diameter(root):
    max_diam = [0]
    def dfs(node):
        if not node:
            return 0
        left = dfs(node.left)
        right = dfs(node.right)
        max_diam[0] = max(max_diam[0], left + right)
        return 1 + max(left, right)
    dfs(root)
    return max_diam[0]
```

---

# 16. Greedy Algorithms

## 16.1 What Is a Greedy Algorithm?

A greedy algorithm makes the **locally optimal choice** at each step, hoping to find the global optimum. Unlike DP, it does not reconsider past choices.

**Greedy works when:**
1. **Greedy choice property**: A global optimum can be reached by making local optimal choices
2. **Optimal substructure**: The problem has optimal substructure (same as DP)

---

## 16.2 Classic Greedy Problems

### Activity Selection (Interval Scheduling)
```python
def activity_selection(intervals):
    # Sort by end time
    intervals.sort(key=lambda x: x[1])
    count = 0
    last_end = float('-inf')
    for start, end in intervals:
        if start >= last_end:
            count += 1
            last_end = end
    return count
# Time: O(n log n)
```

### Interval Merging
```python
def merge_intervals(intervals):
    intervals.sort(key=lambda x: x[0])
    merged = [intervals[0]]
    for start, end in intervals[1:]:
        if start <= merged[-1][1]:
            merged[-1][1] = max(merged[-1][1], end)
        else:
            merged.append([start, end])
    return merged
```

### Huffman Coding
```python
import heapq

def huffman_codes(freq):
    heap = [[f, [char, ""]] for char, f in freq.items()]
    heapq.heapify(heap)
    while len(heap) > 1:
        lo = heapq.heappop(heap)
        hi = heapq.heappop(heap)
        for pair in lo[1:]:
            pair[1] = '0' + pair[1]
        for pair in hi[1:]:
            pair[1] = '1' + pair[1]
        heapq.heappush(heap, [lo[0] + hi[0]] + lo[1:] + hi[1:])
    return sorted(heap[0][1:], key=lambda p: len(p[1]))
```

### Fractional Knapsack
```python
def fractional_knapsack(weights, values, capacity):
    items = sorted(zip(values, weights), key=lambda x: x[0]/x[1], reverse=True)
    total_value = 0
    for value, weight in items:
        if capacity >= weight:
            total_value += value
            capacity -= weight
        else:
            total_value += value * (capacity / weight)
            break
    return total_value
```

### Jump Game II (Minimum Jumps)
```python
def min_jumps(nums):
    jumps = curr_end = curr_farthest = 0
    for i in range(len(nums) - 1):
        curr_farthest = max(curr_farthest, i + nums[i])
        if i == curr_end:
            jumps += 1
            curr_end = curr_farthest
    return jumps
```

---

# 17. Bit Manipulation

## 17.1 Bitwise Operators

| Operator | Symbol | Description | Example |
|---|---|---|---|
| AND | & | 1 if both bits are 1 | 5 & 3 = 1 (101 & 011 = 001) |
| OR | \| | 1 if at least one bit is 1 | 5 \| 3 = 7 (101 \| 011 = 111) |
| XOR | ^ | 1 if bits are different | 5 ^ 3 = 6 (101 ^ 011 = 110) |
| NOT | ~ | Flip all bits | ~5 = -6 |
| Left Shift | << | Shift bits left (multiply by 2ⁿ) | 5 << 1 = 10 |
| Right Shift | >> | Shift bits right (divide by 2ⁿ) | 5 >> 1 = 2 |

## 17.2 Bit Tricks

```python
# Check if number is even/odd
x & 1 == 0  # even
x & 1 == 1  # odd

# Multiply/divide by powers of 2
x << n  # x * 2^n
x >> n  # x / 2^n (floor)

# Check if power of 2
x > 0 and (x & (x-1)) == 0

# Get ith bit
(x >> i) & 1

# Set ith bit
x | (1 << i)

# Clear ith bit
x & ~(1 << i)

# Toggle ith bit
x ^ (1 << i)

# Clear lowest set bit
x & (x - 1)

# Get lowest set bit
x & (-x)

# Count set bits (Brian Kernighan)
def count_bits(n):
    count = 0
    while n:
        n &= (n - 1)
        count += 1
    return count

# Swap without temp variable
a ^= b
b ^= a
a ^= b

# XOR tricks
n ^ n == 0      # Number XORed with itself is 0
n ^ 0 == n      # Number XORed with 0 is itself
```

## 17.3 Classic Bit Problems

```python
# Single Number (find element appearing once, all others appear twice)
def single_number(nums):
    result = 0
    for num in nums:
        result ^= num
    return result

# Single Number II (all others appear three times)
def single_number_ii(nums):
    ones, twos = 0, 0
    for num in nums:
        ones = (ones ^ num) & ~twos
        twos = (twos ^ num) & ~ones
    return ones

# Reverse bits of a 32-bit integer
def reverse_bits(n):
    result = 0
    for _ in range(32):
        result = (result << 1) | (n & 1)
        n >>= 1
    return result

# Number of 1 bits (Hamming weight)
def hamming_weight(n):
    count = 0
    while n:
        count += n & 1
        n >>= 1
    return count

# Missing number in array [0..n]
def missing_number(nums):
    n = len(nums)
    return n * (n+1) // 2 - sum(nums)
    # Or XOR approach: XOR all indices and values
```

---

# 18. Advanced Data Structures

## 18.1 Trie (Prefix Tree)

A Trie stores strings character by character. Each node represents a character and has up to 26 children (for lowercase English).

```
Trie storing: ["apple", "app", "apt", "bat"]

root
├── a
│   └── p
│       ├── p (end)
│       │   └── l
│       │       └── e (end)
│       └── t (end)
└── b
    └── a
        └── t (end)
```

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word):           # O(m) — m = word length
        node = self.root
        for ch in word:
            if ch not in node.children:
                node.children[ch] = TrieNode()
            node = node.children[ch]
        node.is_end = True

    def search(self, word):           # O(m)
        node = self.root
        for ch in word:
            if ch not in node.children:
                return False
            node = node.children[ch]
        return node.is_end

    def starts_with(self, prefix):    # O(m)
        node = self.root
        for ch in prefix:
            if ch not in node.children:
                return False
            node = node.children[ch]
        return True

    def delete(self, word):           # O(m)
        def _delete(node, word, depth):
            if depth == len(word):
                node.is_end = False
                return len(node.children) == 0
            ch = word[depth]
            if ch not in node.children:
                return False
            should_delete = _delete(node.children[ch], word, depth+1)
            if should_delete:
                del node.children[ch]
                return len(node.children) == 0
            return False
        _delete(self.root, word, 0)
```

**Trie Applications:**
- Autocomplete
- Spell checker
- IP routing (longest prefix match)
- Word search in a 2D board

---

## 18.2 Fenwick Tree (Binary Indexed Tree)

Efficient data structure for prefix sum queries and point updates.

```python
class FenwickTree:
    def __init__(self, n):
        self.n = n
        self.tree = [0] * (n + 1)

    def update(self, i, delta):     # O(log n) — i is 1-indexed
        while i <= self.n:
            self.tree[i] += delta
            i += i & (-i)           # Add lowest set bit

    def query(self, i):             # O(log n) — prefix sum [1..i]
        total = 0
        while i > 0:
            total += self.tree[i]
            i -= i & (-i)           # Remove lowest set bit
        return total

    def range_query(self, l, r):    # O(log n) — sum [l..r]
        return self.query(r) - self.query(l - 1)
```

**Why it works**: Each index `i` in the Fenwick tree stores the sum of elements in the range `[i - lowbit(i) + 1, i]`.

---

## 18.3 Sparse Table (Range Minimum Query)

For static arrays, allows O(1) range minimum/maximum queries after O(n log n) preprocessing.

```python
import math

class SparseTable:
    def __init__(self, arr):
        n = len(arr)
        LOG = max(1, int(math.log2(n)) + 1)
        self.table = [[0]*n for _ in range(LOG)]
        self.table[0] = arr[:]
        for j in range(1, LOG):
            for i in range(n - (1 << j) + 1):
                self.table[j][i] = min(self.table[j-1][i],
                                       self.table[j-1][i + (1 << (j-1))])

    def query(self, l, r):          # O(1) range minimum query
        j = int(math.log2(r - l + 1))
        return min(self.table[j][l], self.table[j][r - (1 << j) + 1])
```

---

## 18.4 Skip List

A probabilistic data structure offering O(log n) expected time for search, insert, delete. Used in Redis.

```
Level 3: -∞ ────────────────────────────── 50 ────── +∞
Level 2: -∞ ──── 10 ──────────── 40 ─────  50 ─ 60 ─ +∞
Level 1: -∞ ─ 5 ─ 10 ─ 20 ─ 30 ─ 40 ─ 45 ─ 50 ─ 60 ─ +∞
```

---

## 18.5 B-Tree and B+ Tree

Multi-way search trees used in databases and file systems.

**B-Tree properties** (order m):
- Every node has at most m children
- Every non-root, non-leaf has at least ⌈m/2⌉ children
- Root has at least 2 children (unless leaf)
- All leaves at same level
- A node with k children has k-1 keys

**B+ Tree**: All data in leaves; internal nodes are purely for navigation. Leaves form a linked list for range queries. Used in MySQL InnoDB.

---

# 19. String Algorithms

## 19.1 KMP (Knuth-Morris-Pratt)

Finds all occurrences of a pattern in a text in O(n + m).

```python
def kmp_search(text, pattern):
    n, m = len(text), len(pattern)
    if m == 0:
        return [0]

    # Build failure function (partial match table)
    lps = [0] * m
    length = 0
    i = 1
    while i < m:
        if pattern[i] == pattern[length]:
            length += 1
            lps[i] = length
            i += 1
        elif length > 0:
            length = lps[length - 1]
        else:
            lps[i] = 0
            i += 1

    # Search
    results = []
    i = j = 0
    while i < n:
        if text[i] == pattern[j]:
            i += 1
            j += 1
        if j == m:
            results.append(i - j)
            j = lps[j - 1]
        elif i < n and text[i] != pattern[j]:
            if j > 0:
                j = lps[j - 1]
            else:
                i += 1
    return results
# Time: O(n + m), Space: O(m)
```

## 19.2 Rabin-Karp (Rolling Hash)

Uses hashing for pattern matching. Average O(n + m), worst O(nm).

```python
def rabin_karp(text, pattern):
    n, m = len(text), len(pattern)
    BASE, MOD = 256, 10**9 + 7
    pattern_hash = 0
    text_hash = 0
    h = 1

    for _ in range(m - 1):
        h = (h * BASE) % MOD

    for i in range(m):
        pattern_hash = (BASE * pattern_hash + ord(pattern[i])) % MOD
        text_hash = (BASE * text_hash + ord(text[i])) % MOD

    results = []
    for i in range(n - m + 1):
        if pattern_hash == text_hash:
            if text[i:i+m] == pattern:  # Verify to avoid hash collision
                results.append(i)
        if i < n - m:
            text_hash = (BASE * (text_hash - ord(text[i]) * h) + ord(text[i+m])) % MOD
            text_hash = (text_hash + MOD) % MOD
    return results
```

## 19.3 Z-Algorithm

Computes Z-array where Z[i] = length of longest substring starting at i that is also a prefix of the string.

```python
def z_function(s):
    n = len(s)
    z = [0] * n
    z[0] = n
    l = r = 0
    for i in range(1, n):
        if i < r:
            z[i] = min(r - i, z[i - l])
        while i + z[i] < n and s[z[i]] == s[i + z[i]]:
            z[i] += 1
        if i + z[i] > r:
            l, r = i, i + z[i]
    return z
# Time: O(n)
```

## 19.4 Manacher's Algorithm (Longest Palindromic Substring)

Finds the longest palindromic substring in O(n).

```python
def manachers(s):
    t = '#' + '#'.join(s) + '#'
    n = len(t)
    p = [0] * n
    center = right = 0
    for i in range(n):
        mirror = 2 * center - i
        if i < right:
            p[i] = min(right - i, p[mirror])
        while i - p[i] - 1 >= 0 and i + p[i] + 1 < n and t[i-p[i]-1] == t[i+p[i]+1]:
            p[i] += 1
        if i + p[i] > right:
            center, right = i, i + p[i]
    max_len, center_idx = max((v, i) for i, v in enumerate(p))
    start = (center_idx - max_len) // 2
    return s[start:start + max_len]
# Time: O(n)
```

---

# 20. Problem-Solving Patterns & Interview Tips

## 20.1 Recognizing Patterns

| If the problem asks... | Consider... |
|---|---|
| Pairs in sorted array | Two Pointers |
| Contiguous subarray | Sliding Window |
| Top K elements | Heap / QuickSelect |
| All permutations/subsets | Backtracking |
| Repeated subproblems | DP / Memoization |
| Shortest path (unweighted) | BFS |
| Shortest path (weighted) | Dijkstra / Bellman-Ford |
| Optimal choice at each step | Greedy |
| Prefix/range queries | Prefix Sum / Segment Tree |
| String pattern matching | KMP / Rabin-Karp |
| Prefix matching | Trie |
| Multiple disjoint sets | Union-Find |
| Tree path problems | DFS with return values |
| Binary search on answer | Binary Search |
| Next greater/smaller | Monotonic Stack |

---

## 20.2 Time and Space Complexity Cheat Sheet

### Data Structures

| DS | Access | Search | Insert | Delete | Space |
|---|---|---|---|---|---|
| Array | O(1) | O(n) | O(n) | O(n) | O(n) |
| Dynamic Array | O(1) | O(n) | O(1)* | O(n) | O(n) |
| Linked List | O(n) | O(n) | O(1) | O(1)** | O(n) |
| Hash Table | N/A | O(1)* | O(1)* | O(1)* | O(n) |
| BST (balanced) | O(log n) | O(log n) | O(log n) | O(log n) | O(n) |
| Heap | O(1) top | O(n) | O(log n) | O(log n) | O(n) |
| Trie | O(m) | O(m) | O(m) | O(m) | O(ALPHABET×n×m) |

`*` = amortized, `**` = given a pointer to the node

### Sorting Algorithms (Recap)

| Algorithm | Best | Average | Worst | Space | Stable |
|---|---|---|---|---|---|
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | No |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) | No |
| Tim Sort | O(n) | O(n log n) | O(n log n) | O(n) | Yes |

---

## 20.3 Interview Approach

### Step-by-Step Framework

1. **Clarify** — Ask about constraints, edge cases, input/output format
   - Array size? Can it be empty? Sorted? Duplicates?
   - Integer overflow? Negative numbers?

2. **Examples** — Work through 1-2 examples manually

3. **Brute Force** — State the brute force solution first
   - Shows you understand the problem
   - Gives a baseline complexity to improve

4. **Optimize** — Use patterns/data structures to improve
   - Can we preprocess? Sort? Use extra memory?
   - What bottleneck can be removed?

5. **Code** — Write clean, correct code
   - Use meaningful variable names
   - Handle edge cases

6. **Test** — Trace through your code with examples
   - Normal case, edge cases, empty input

---

## 20.4 Common Pitfalls

```python
# 1. Integer overflow — use Python's arbitrary precision or check in Java/C++
# In Python: not an issue. In Java: use long instead of int

# 2. Off-by-one errors in binary search
# Always verify: left <= right or left < right?
# Which side does mid go on?

# 3. Modifying a list while iterating
# BAD:
for item in lst:
    if condition: lst.remove(item)  # Skips elements!
# GOOD: iterate over a copy or use list comprehension
lst = [item for item in lst if not condition]

# 4. Shallow vs deep copy
import copy
deep = copy.deepcopy(matrix)  # Use for nested structures

# 5. Forgetting to handle empty input
def process(arr):
    if not arr: return []   # Always check!

# 6. Stack overflow from deep recursion
import sys
sys.setrecursionlimit(10**6)  # Or convert to iterative

# 7. Using mutable default argument
def bad(lst=[]):    # BAD: shared across calls
    lst.append(1)

def good(lst=None): # GOOD: create new list each time
    if lst is None:
        lst = []
    lst.append(1)
```

---

## 20.5 Space Optimization Tricks

```python
# 1. In-place algorithms — modify input array instead of creating new one

# 2. Rolling array — only keep last 1 or 2 rows of DP table
# Instead of dp[n][m], use dp[2][m] or just two 1D arrays

# 3. Bit masking for small sets
# Instead of set of items 0..n, use an integer bitmask

# 4. Compression — if values are large but count is small, compress them
vals = sorted(set(arr))
compress = {v: i for i, v in enumerate(vals)}
arr = [compress[x] for x in arr]
```

---

## 20.6 Master Problem Categories

### Arrays & Strings
- Two Sum, Three Sum, Four Sum
- Sliding Window Maximum/Minimum
- Trapping Rain Water
- Maximum Subarray (Kadane's)
- Container with Most Water
- Rotate Array, Rotate Matrix

### Linked Lists
- Reverse Linked List (iterative + recursive)
- Detect and find cycle
- Merge K sorted lists
- LRU Cache implementation
- Clone list with random pointers

### Trees
- All traversals (iterative + recursive)
- Validate BST
- LCA, Maximum Path Sum
- Serialize/Deserialize
- Construct tree from traversals

### Graphs
- Number of islands (DFS/BFS)
- Clone graph
- Course schedule (topological sort)
- Word ladder (BFS)
- Alien dictionary

### DP Classics
- Knapsack (0/1, unbounded, fractional)
- Longest Common Subsequence
- Edit Distance
- Coin Change (min coins, number of ways)
- Longest Increasing Subsequence
- Matrix Chain Multiplication
- Egg Drop Problem
- Palindrome DP

### Backtracking
- Permutations, Combinations, Subsets
- N-Queens
- Sudoku Solver
- Word Search
- Generate Parentheses

---

## 20.7 Big O Summary for Common Patterns

```
Single loop:                    O(n)
Two nested loops:               O(n²)
Loop + binary search:           O(n log n)
Divide & conquer (halving):     O(n log n)
Binary search:                  O(log n)
BFS/DFS on graph:               O(V + E)
Heap operations × n:            O(n log n)
DP with 1D state:               O(n) or O(n²)
DP with 2D state:               O(n²) or O(n·m)
Backtracking (permutations):    O(n!)
Backtracking (subsets):         O(2ⁿ)
```

---

## 20.8 Quick Reference: Python Built-ins for DSA

```python
# Sorting
sorted(arr)                         # O(n log n), returns new list
arr.sort()                          # O(n log n), in-place
sorted(arr, key=lambda x: -x)       # Sort descending
sorted(items, key=lambda x: x[1])   # Sort by second element

# Binary search (bisect module)
import bisect
bisect.bisect_left(arr, x)   # Index of first element >= x
bisect.bisect_right(arr, x)  # Index of first element > x
bisect.insort(arr, x)        # Insert x maintaining sorted order

# Heap
import heapq
heapq.heapify(arr)           # Build min-heap in O(n)
heapq.heappush(arr, x)       # Push in O(log n)
heapq.heappop(arr)           # Pop min in O(log n)
heapq.nlargest(k, arr)       # k largest in O(n log k)
heapq.nsmallest(k, arr)      # k smallest in O(n log k)

# Collections
from collections import Counter, defaultdict, deque, OrderedDict
Counter(arr)                 # Frequency dict
defaultdict(list)            # Dict with default factory
deque(maxlen=k)              # O(1) popleft

# Itertools
from itertools import permutations, combinations, product
list(permutations([1,2,3]))         # All permutations
list(combinations([1,2,3], 2))      # All 2-element combinations
list(product([0,1], repeat=3))      # Cartesian product

# Math
import math
math.gcd(a, b)               # GCD
math.lcm(a, b)               # LCM (Python 3.9+)
math.isqrt(n)                # Integer square root
math.log2(n)                 # Log base 2
math.inf                     # Infinity
float('inf')                 # Also infinity
```

---

## 20.9 Interview Complexity Targets

| Input Size | Expected Complexity |
|---|---|
| n ≤ 10 | O(n!), O(2ⁿ) acceptable |
| n ≤ 20 | O(2ⁿ) or O(n² · 2ⁿ) |
| n ≤ 100 | O(n³) or better |
| n ≤ 1,000 | O(n²) or better |
| n ≤ 10,000 | O(n² log n) or better |
| n ≤ 100,000 | O(n log n) or better |
| n ≤ 1,000,000 | O(n) or O(n log n) |
| n > 10,000,000 | O(n) or O(log n) |

---

## 20.10 Essential Formulas

```
Sum of 1 to n:                n(n+1)/2
Sum of geometric series:      a(rⁿ - 1)/(r - 1)
Number of nodes in full       2^(h+1) - 1
  binary tree of height h:
Height of complete binary     floor(log₂ n)
  tree with n nodes:
Number of leaves in           ceil(n/2)
  complete binary tree:
Master theorem cases:         T(n) = aT(n/b) + f(n)
Stirling's approximation:     n! ≈ √(2πn) × (n/e)ⁿ
```

---

*End of DSA Comprehensive Notes*

---

> **Study Strategy:**
> 1. Understand each concept conceptually before memorizing code
> 2. Implement every algorithm from scratch at least once
> 3. Practice on LeetCode/HackerRank — aim for 200+ problems
> 4. Focus on patterns, not individual problems
> 5. Review time/space complexity for every solution you write
> 6. Practice explaining your thought process aloud (for interviews)

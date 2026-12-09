# **C++ LINKED LIST FUNDAMENTALS – NOTES 01**

## **1. What is a Struct in C++?**

A `struct` (structure) is a user-defined data type in C++ that groups multiple variables together under one name.

It acts as a blueprint for creating objects.

**Example:**

```
struct Student {
    int age;
    string name;
};
```

Explanation:

- `struct` – Keyword used to create a structure.
- `Student` – Name of the structure.
- `age` and `name` – Members (variables) of the structure.

**Creating an object:**

```
Student s1;

s1.age = 21;
s1.name = "Pavan";
```

Here, `s1` is an object of the `Student` structure.

## **2. What is a Linked List?**

A Linked List is a linear data structure in which elements (called nodes) are connected using pointers.

Each node contains two things:

1. **Data (**`val`**):** Stores the actual value.
2. **Pointer (**`next`**):** Stores the address of the next node.

Example:

```
10 -> 20 -> 30 -> NULL
```

- First node stores 10.
- Second node stores 20.
- Third node stores 30.
- Last node points to NULL because there is no next node.

## **3. Understanding the ListNode Structure**

LeetCode provides the following structure in linked list problems:

```
struct ListNode {
    int val;
    ListNode* next;

    ListNode() : val(0), next(nullptr) {}

    ListNode(int x) : val(x), next(nullptr) {}

    ListNode(int x, ListNode* next) : val(x), next(next) {}
};
```

### **A.&#x20;**`struct ListNode`

Creates a structure called `ListNode`.

It acts as a blueprint for creating linked list nodes.

### **B.&#x20;**`int val`

```
int val;
```

Stores the actual integer value of the node.

Example: `val = 10`.

### **C.&#x20;**`ListNode* next`

```
ListNode* next;
```

This is a pointer that stores the address of another `ListNode`.

Breakdown:

- `ListNode` – Data type.
- `*` – Indicates a pointer.
- `next` – Variable name.

The first node's `next` pointer stores the address of the second node.

```
Node 1                  Node 2
+---------+             +---------+
| val: 10 |             | val: 20 |
| next    | ----------> | next    |
+---------+             +---------+
```

## **4. What is nullptr?**

`nullptr` represents a null pointer, meaning the pointer is not pointing to any object.

Example:

```
ListNode* next = nullptr;
```

This means no next node is connected.

The last node in a linked list always points to `nullptr`.

```
10 -> 20 -> 30 -> NULL
```

## **5. What is a Constructor?**

A constructor is a special function inside a class or struct that automatically executes when an object is created.

Important properties:

- Constructor name must be the same as the class/struct name.
- It does not have a return type, not even `void`.
- It executes automatically when an object is created.
- It can accept parameters.

**Example:**

```
struct Student {
    int age;

    Student() {
        age = 21;
    }
};
```

When we write:

```
Student s1;
```

The constructor automatically executes and initializes `s1.age` to 21.

## **6. Understanding the Three ListNode Constructors**

LeetCode provides three constructors to make node creation easier.

### **Constructor 1: No arguments**

```
ListNode() : val(0), next(nullptr) {}
```

Meaning:

- Initializes `val` to 0.
- Initializes `next` to nullptr.

Equivalent normal syntax:

```
ListNode() {
    val = 0;
    next = nullptr;
}
```

Usage:

```
ListNode* node = new ListNode();
```

Result:

```
val = 0
next = nullptr
```

### **Constructor 2: One argument**

```
ListNode(int x) : val(x), next(nullptr) {}
```

Meaning:

- Initializes `val` with the value of `x`.
- Initializes `next` to nullptr.

Equivalent normal syntax:

```
ListNode(int x) {
    val = x;
    next = nullptr;
}
```

Usage:

```
ListNode* node = new ListNode(10);
```

Result:

```
val = 10
next = nullptr
```

### **Constructor 3: Two arguments**

```
ListNode(int x, ListNode* next) : val(x), next(next) {}
```

Meaning:

- Initializes `val` with `x`.
- Initializes `next` with the address passed as an argument.

Equivalent normal syntax:

```
ListNode(int x, ListNode* next) {
    val = x;
    this->next = next;
}
```

Here:

- `this->next` refers to the current node's member variable.
- `next` refers to the constructor parameter.

Usage:

```
ListNode* node2 = new ListNode(20, nullptr);
ListNode* node1 = new ListNode(10, node2);
```

Result:

```
node1                  node2
+---------+            +---------+
| val: 10 |            | val: 20 |
| next    | ---------->| next    |
+---------+            +---------+
                       | NULL    |
                       +---------+
```

## **7. What is an Initializer List?**

This syntax:

```
ListNode() : val(0), next(nullptr) {}
```

Is called a **Member Initializer List**.

It initializes member variables before the constructor body executes.

General syntax:

```
ConstructorName() : variable1(value1), variable2(value2) {
    // Constructor body
}
```

For beginners, remember that:

```
ListNode() : val(0), next(nullptr) {}
```

Can be written as:

```
ListNode() {
    val = 0;
    next = nullptr;
}
```

Both achieve the same result in this example.

Initializer lists are particularly important when initializing `const` members, reference members, and members that don't have default constructors.

## **8. What is the&#x20;**`new`**&#x20;Keyword?**

The `new` keyword dynamically creates an object in memory and returns its address.

Example:

```
ListNode* node = new ListNode(10);
```

Explanation:

1. `new ListNode(10)` creates a new node with value 10.
2. It returns the address of that node.
3. `ListNode* node` stores that address.

The pointer `node` allows us to access the newly created node.

## **9. Building a Linked List Manually**

Consider the following code:

```
ListNode* first = new ListNode(10);
ListNode* second = new ListNode(20);
ListNode* third = new ListNode(30);

first->next = second;
second->next = third;
```

What happens?

1. Creates the first node with value 10.
2. Creates the second node with value 20.
3. Creates the third node with value 30.
4. Connects the first node to the second node.
5. Connects the second node to the third node.

Result:

```
first
  |
  v
+------+     +------+     +------+
|  10  | --> |  20  | --> |  30  |
+------+     +------+     +------+
                            |
                           NULL
```

The linked list is:

```
10 -> 20 -> 30 -> NULL
```

## **10. What is the Arrow Operator (**`->`**)?**

The arrow operator is used to access members of an object through a pointer.

Example:

```
first->next = second;
```

Meaning:

Access the `next` variable of the node pointed to by `first` and assign the address stored in `second` to it.

The arrow operator is equivalent to:

```
(*first).next = second;
```

Other examples:

```
first->val;   // Access the value of the node.
first->next;  // Access the next pointer.
```

### **Difference between&#x20;**`.`**&#x20;and&#x20;**`->`

| Operator | Usage                           |
| -------- | ------------------------------- |
| `.`      | Access members using an object. |
| `->`     | Access members using a pointer. |

Example:

```
Student s1;
s1.age = 21;
```

Here, `s1` is an object, so we use `.`.

```
ListNode* first = new ListNode(10);
first->val = 20;
```

Here, `first` is a pointer, so we use `->`.

# **11. Vector vs Linked List – Why Do We Need Linked Lists?**

We can use vectors to store elements in C++. So why do we need Linked Lists?

**Answer:** Vectors and Linked Lists solve similar problems, but they have different performance characteristics and memory structures.

## **A. How Vector Stores Data**

A vector stores elements in **contiguous memory locations**, meaning elements are stored next to each other in memory.

Example:

```
vector<int> v = {10, 20, 30, 40};
```

Memory representation:

```
Index:    0     1     2     3
        +----+----+----+----+
        | 10 | 20 | 30 | 40 |
        +----+----+----+----+
```

You can access any element directly:

```
cout << v[2];  // 30
```

Time complexity: O(1).

## **B. How Linked List Stores Data**

A Linked List stores elements in separate nodes. Each node contains:

- Data.
- Address of the next node.

Example:

```
+------+     +------+     +------+     +------+
|  10  | --> |  20  | --> |  30  | --> |  40  |
+------+     +------+     +------+     +------+
```

Unlike vectors, nodes don't need to be stored next to each other in memory.

To access 30, you must start from the first node and follow the pointers.

Time complexity: O(n).

## **C. Why Use Linked Lists Instead of Vectors?**

The biggest reason is **insertion and deletion**.

Imagine you have:

```
10  20  30  40  50
```

You want to insert 25 between 20 and 30.

### **In a Vector**

You need to shift elements to make space.

```
Before:
10  20  30  40  50

After:
10  20  25  30  40  50
```

Elements after the insertion position need to move.

Time complexity: O(n) in the general case.

### **In a Linked List**

You only need to change pointers.

Before:

```
10 -> 20 -> 30 -> 40
```

After:

```
10 -> 20 -> 25 -> 30 -> 40
```

We create a new node containing 25 and update the pointers.

Time complexity: O(1), provided you already have a pointer to the insertion position.

**Important:** Finding the insertion position can still take O(n). The O(1) complexity applies only when the required position is already known.

## **D. Vector vs Linked List – Complexity Comparison**

| Operation           | Vector         | Linked List                       |
| ------------------- | -------------- | --------------------------------- |
| Access by index     | O(1)           | O(n)                              |
| Search              | O(n)           | O(n)                              |
| Insert at beginning | O(n)           | O(1)                              |
| Delete at beginning | O(n)           | O(1)                              |
| Insert at end       | O(1) amortized | O(1) with tail pointer            |
| Delete at end       | O(1)           | O(n) for singly linked list       |
| Insert in middle    | O(n)           | O(1) if position is already known |

Note: Linked List insertion/deletion is O(1) only when you already have the required node or predecessor. Finding that position can take O(n).

## **E. Real-World Example – Music Playlist**

Imagine a music playlist:

```
Song A -> Song B -> Song C -> Song D
```

You want to remove Song B.

In a Linked List:

```
Song A -> Song C -> Song D
```

You just change the pointer from Song A to Song C (assuming you already have the relevant node).

This is one situation where linked lists are useful.

## **F. Why Don't We Always Use Linked Lists?**

Linked Lists also have disadvantages:

1. No direct access using indices.
2. Extra memory is required to store pointers.
3. Poor cache locality compared with vectors.
4. Traversal is slower because we follow pointers.
5. Searching takes O(n).

In practice, vectors are often preferred when you need general-purpose dynamic storage and frequent indexing.

Linked Lists are useful when you frequently insert/delete elements at known positions and need stable node references or iterators.

## **G. When Should We Use Which Data Structure?**

| Situation                                | Preferred Data Structure      |
| ---------------------------------------- | ----------------------------- |
| Frequent random access                   | Vector                        |
| Frequent insertion/deletion at beginning | Linked List                   |
| Stack implementation                     | Vector or Linked List         |
| Queue implementation                     | Deque or Linked List          |
| LRU Cache                                | Doubly Linked List + Hash Map |
| Sorting/accessing elements by index      | Vector                        |

## **H. Important Interview Concept – LRU Cache**

Why does an LRU Cache use a Doubly Linked List + Hash Map?

- **Hash Map:** Provides O(1) average lookup.
- **Doubly Linked List:** Provides O(1) removal and repositioning of nodes when their addresses are known.

This is a very common Amazon SDE interview topic.

# **12. Quick Revision**

| Concept          | Meaning                                                    |
| ---------------- | ---------------------------------------------------------- |
| `struct`         | Creates a user-defined data type.                          |
| `ListNode`       | Blueprint for creating a linked list node.                 |
| `int val`        | Stores the node's value.                                   |
| `ListNode* next` | Pointer to another node.                                   |
| `nullptr`        | Pointer points to nothing.                                 |
| Constructor      | Automatically executes when an object is created.          |
| `new`            | Dynamically creates an object and returns its address.     |
| Initializer list | Initializes members before the constructor body.           |
| `->`             | Accesses members through a pointer.                        |
| `.`              | Accesses members through an object.                        |
| `this`           | Pointer to the current object.                             |
| Vector           | Dynamic array with contiguous memory.                      |
| Linked List      | Nodes connected through pointers.                          |
| O(1) insertion   | Possible when the required node/position is already known. |

## **13. Standard ListNode Structure to Remember**

This is the basic structure you will encounter in almost every LeetCode linked list problem:

```
struct ListNode {
    int val;
    ListNode* next;

    ListNode(int x) {
        val = x;
        next = nullptr;
    }
};
```
## **14. Dummy node: `new` vs. copying the pointer vs. `delete` (added 9 Dec, from LC 143)**

**Your note, as written:**

```
ListNode* dummy= new ListNode() // here we are creating a new node. so more memory usage.
ListNode* ans=dummy;
delete dummy;

here we are just storing the address of dummy in ans, no new node been created, so better memory usage
```

**Correction (read this part carefully):**

- `ListNode* dummy = new ListNode();` creates **one** node on the heap. That is O(1) extra memory, not a real cost. The real problem: if you never `delete` it, it is a **memory leak**.
- `ListNode* ans = dummy;` is correct: it only copies the **address**. No new node is created. `ans` and `dummy` now point to the **same** node.
- `delete dummy;` frees **that same node**. So `ans` now points to freed memory (a **dangling pointer**). Using `ans->next` after this is **undefined behaviour**. Copying the pointer does not save memory, and deleting through one copy kills the node for both.

**Two correct ways:**

```
// (a) heap dummy: save what you need BEFORE delete
ListNode* dummy = new ListNode(0);
ListNode* tail = dummy;
// ... build the list from tail ...
ListNode* result = dummy->next;   // save first
delete dummy;                      // now free the dummy
return result;

// (b) stack dummy: no new, no delete, no leak (preferred)
ListNode dummy(0);
ListNode* tail = &dummy;
// ... build the list from tail ...
return dummy.next;
```

**Rule:** every `new` needs exactly one `delete`, and never use a pointer (or any copy of it) after the `delete`.

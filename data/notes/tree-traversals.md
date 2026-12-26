# Binary Tree Traversals (Preorder, Inorder, Postorder) – Notes 02

## 1. What is Tree Traversal?

Tree traversal means visiting every node in a binary tree in a particular order.

There are three main types of Depth First Search (DFS) traversals:

1. Preorder
2. Inorder
3. Postorder

We use recursion to implement all three.

## 2. Example Binary Tree

We will use this same tree to understand all three traversals.

```text
        1
       / \
      2   3
     / \
    4   5
```

## 3. Preorder Traversal

**Order: Root → Left → Right (NLR)**

### Steps

1. Visit the root first.
2. Traverse the entire left subtree.
3. Traverse the entire right subtree.

### Dry Run

- Visit 1 (root).
- Go left → visit 2.
- Go left → visit 4.
- Go back → visit 5.
- Go back to root → visit 3.

### Output

`1 → 2 → 4 → 5 → 3`

### C++ Code

```cpp
void preorder(TreeNode* root) {

    if(root == NULL) return;

    cout << root->val << " ";

    preorder(root->left);

    preorder(root->right);
}
```

**Important:** Print the root before both recursive calls.

## 4. Inorder Traversal

**Order: Left → Root → Right (LNR)**

### Steps

1. Traverse the entire left subtree.
2. Visit the root.
3. Traverse the entire right subtree.

### Dry Run

- Start at 1 and go left to 2.
- From 2, go left to 4.
- 4 has no left child, so print 4.
- Return to 2 and print 2.
- Go right to 5 and print 5.
- Return to 1 and print 1.
- Go right to 3 and print 3.

### Output

`4 → 2 → 5 → 1 → 3`

### C++ Code

```cpp
void inorder(TreeNode* root) {

    if(root == NULL) return;

    inorder(root->left);

    cout << root->val << " ";

    inorder(root->right);
}
```

**Important:** Print the root between the two recursive calls.

## 5. Postorder Traversal

**Order: Left → Right → Root (LRN)**

### Steps

1. Traverse the entire left subtree.
2. Traverse the entire right subtree.
3. Visit the root last.

### Dry Run

- Start at 1 and go left to 2.
- From 2, go left to 4 and print 4.
- Go right to 5 and print 5.
- Both children of 2 are finished, so print 2.
- Go right from 1 to 3 and print 3.
- Both children of 1 are finished, so print 1.

### Output

`4 → 5 → 2 → 3 → 1`

### C++ Code

```cpp
void postorder(TreeNode* root) {

    if(root == NULL) return;

    postorder(root->left);

    postorder(root->right);

    cout << root->val << " ";
}
```

**Important:** Print the root after both recursive calls.

## 6. Comparison of All Three Traversals

Using the same tree:

| Traversal | Order | Output |
|---|---|---|
| Preorder | Root → Left → Right | 1 2 4 5 3 |
| Inorder | Left → Root → Right | 4 2 5 1 3 |
| Postorder | Left → Right → Root | 4 5 2 3 1 |

### Easy way to remember

- Preorder: Root comes FIRST.
- Inorder: Root comes IN BETWEEN.
- Postorder: Root comes LAST.

## 7. Understanding the Recursive Code

All three functions have the same structure:

```cpp
if(root == NULL) return;
```

This is the **base condition**.

When recursion reaches a NULL node, it stops going further and returns to the previous function call.

The only difference between the three traversals is the position of:

```cpp
cout << root->val;
```

| Traversal | Print position |
|---|---|
| Preorder | Before recursion |
| Inorder | Between recursive calls |
| Postorder | After recursion |

## 8. Time and Space Complexity

For all three traversals:

- **Time Complexity:** O(N), because every node is visited exactly once.
- **Space Complexity:** O(H), because of the recursive call stack, where H is the tree height.

For a balanced tree, H is approximately O(log N).

For a completely skewed tree, H can be O(N).

## 9. Where Are These Traversals Used?

| Traversal | Common applications |
|---|---|
| Preorder | Copying a tree, serializing a tree |
| Inorder | Getting sorted values from a BST |
| Postorder | Deleting a tree, calculating subtree properties |

**Important LeetCode problem:**

- LC 105 – Construct Binary Tree from Preorder and Inorder Traversal.
- LC 106 – Construct Binary Tree from Inorder and Postorder Traversal.

## 10. Final Revision Cheat Sheet

```text
PREORDER  = ROOT → LEFT → RIGHT

INORDER   = LEFT → ROOT → RIGHT

POSTORDER = LEFT → RIGHT → ROOT
```

Remember: The recursive calls are almost identical. Only the position of printing changes.

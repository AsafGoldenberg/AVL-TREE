# AVL Tree Implementation

A Python implementation of an AVL Tree, developed as part of the Data Structures course at Tel Aviv University.

This project implements a self-balancing binary search tree from scratch, including insertion, deletion, search, rotations, metadata maintenance, and in-order traversal. The implementation focuses on preserving AVL invariants while supporting efficient dictionary-like operations.

---

## Overview

An AVL tree is a self-balancing binary search tree where the height difference between the left and right subtrees of every node is at most one.

This property ensures that search, insertion, and deletion operations run in logarithmic time.

This implementation includes:

- AVL node representation
- Virtual leaf nodes
- Search by key
- Insertion with rebalancing
- Deletion with rebalancing
- Single and double rotations
- Successor and predecessor lookup
- Tree-to-array traversal
- Tree size tracking
- Balance factor tracking
- Text-based tree visualization

---

## Features

### Core Operations

- `search(key)`  
  Searches for a node by key.

- `insert(key, value, start="root")`  
  Inserts a new key-value pair into the AVL tree and restores balance when needed.

- `delete(node)`  
  Deletes a node from the tree and rebalances the tree upward.

- `avl_to_array()`  
  Returns the tree contents as a sorted list of `(key, value)` tuples.

- `size()`  
  Returns the number of real nodes in the tree.

- `get_root()`  
  Returns the root of the tree.

---

## Rebalancing Logic

The implementation supports all standard AVL rotation cases:

- Left-Left rotation
- Right-Right rotation
- Left-Right rotation
- Right-Left rotation

The tree maintains metadata such as:

- node height
- parent pointers
- balance factor
- tree size
- maximum node pointer

After insertions and deletions, metadata is updated while moving upward through the tree, and rotations are applied when balance violations are detected.

---

## Time Complexity

| Operation | Complexity |
|---|---|
| Search | O(log n) |
| Insert | O(log n) |
| Delete | O(log n) |
| Successor / Predecessor | O(log n) |
| Tree to Array | O(n) |

The logarithmic complexity is maintained by enforcing the AVL balance condition after structural changes.

---

## Project Structure

```text
.
├── AVLTree.py
└── README.md


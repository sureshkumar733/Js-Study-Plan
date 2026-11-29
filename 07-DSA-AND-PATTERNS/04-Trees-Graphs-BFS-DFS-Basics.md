# Trees, Graphs, BFS, and DFS Basics

## 1. Binary Tree Traversals (DFS)

Preorder (`root, left, right`), Inorder (`left, root, right`), Postorder (`left, right, root`)—both recursive and iterative.

## 2. Breadth-First Search (Level Order)

Use a queue to visit nodes level by level (`Binary Tree Level Order Traversal`, shortest path in unweighted graphs).

## 3. Graph Representations and Visited Sets

Adjacency lists (`Map` or `Array`) and grids (`4-directional` offsets). Always track `visited` to avoid infinite cycles.

## 4. Frontend Connections: DOM Tree & Component Trees

Traversing the DOM, flattening nested comments, and finding nodes by ID are direct applications of DFS/BFS.

## Reference Example

```js
function maxDepth(root) {
  if (!root) return 0;
  return 1 + Math.max(maxDepth(root.left), maxDepth(root.right));
}
```

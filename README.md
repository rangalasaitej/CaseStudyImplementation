# Depth Limited BFS in Java

## Objective
Implement Breadth-First Search (BFS) with a depth limit.

## Features
- Traverses a graph level by level.
- Stops expanding nodes when the maximum depth is reached.
- Avoids revisiting nodes using a visited set.

## Example Graph

P
├── Q
│   ├── S
│   │   └── V
│   └── T
│       ├── V
│       └── W
└── R
    ├── T
    └── U
        └── W

## Execution

Source Node: P

Maximum Depth: 3

Output:

[Q, R, S, T, U, V, W]

## Time Complexity

O(V + E)

## Space Complexity

O(V)

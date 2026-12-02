# ExpNo 3 : Implement Breadth First Search Traversal of a Graph

### Name: Jerrin Jose J

### Register Number: 212225040152

## AIM:

To implement Breadth First Search traversal of an undirected graph using Python 3.

## Theory

Breadth First Search explores vertices level by level using a first-in, first-out queue. The start vertex is enqueued and marked visited. Each removed vertex contributes its unvisited neighbours to the queue. Marking vertices when they enter the queue prevents repeated insertion through cycles. The algorithm visits the component reachable from the start. Time complexity is O(V + E) and auxiliary space is O(V).

## DESIGN STEPS

### STEP 1:

Read vertices and edges into an undirected adjacency list.

### STEP 2:

Enqueue the start vertex and mark it visited.

### STEP 3:

Remove the front vertex and append it to the traversal.

### STEP 4:

Enqueue its unvisited neighbours in their input order and mark them visited.

### STEP 5:

Repeat until the queue is empty and display the traversal.

## Program:

```python
from collections import defaultdict, deque
import sys

def traverse(graph, start):
    visited, path = set(), []

    queue = deque([start])
    visited.add(start)
    while queue:
        node = queue.popleft()
        path.append(node)
        for neighbour in graph.get(node, []):
            if neighbour not in visited:
                visited.add(neighbour)
                queue.append(neighbour)
    return path

def main():
    vertex_count, edge_count = map(int, input().split())
    graph = defaultdict(list)
    for _ in range(edge_count):
        u, v = input().split()
        graph[u].append(v)
        graph[v].append(u)
    # Pass a start vertex as an optional command-line argument.
    # Otherwise use the first vertex appearing in the input.
    start = sys.argv[1] if len(sys.argv) > 1 else next(iter(graph), '0')
    print(traverse(graph, start))

if __name__ == '__main__':
    main()
```

## Output:

### Run 1

```text
$ python bfs.py < input_1.txt
```

Input:

```text
7 9
A B
A C
A F
C E
C F
C D
D E
D G
G F
```

Output:

```text
['A', 'B', 'C', 'F', 'E', 'D', 'G']
```

### Run 2

```text
$ python bfs.py < input_2.txt
```

Input:

```text
5 6
0 1
0 2
1 2
1 3
2 4
3 4
```

Output:

```text
['0', '1', '2', '3', '4']
```

## Result:

Thus, a graph was constructed and Breadth First Search traversal was implemented successfully. Both supplied sample traversals were obtained.

## Reference

Lab template: https://github.com/swedha333/DEPTH-FIRST-SEARCH.git

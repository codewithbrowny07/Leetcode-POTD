# LeetCode 2097 — Valid Arrangement of Pairs

## Problem

You are given a 2D integer array `pairs`, where `pairs[i] = [start_i, end_i]`.

Rearrange the pairs into a sequence `pairs'` such that every consecutive pair chains together:

```text
end of pairs'[i-1] == start of pairs'[i]
```

Every pair must be used exactly once. The problem guarantees that a valid arrangement exists, and any valid answer is accepted.

Example:

```text
pairs = [[5, 1], [4, 5], [11, 9], [9, 4]]

[11, 9] → [9, 4] → [4, 5] → [5, 1]

answer = [[11, 9], [9, 4], [4, 5], [5, 1]]
```

```text
pairs = [[1, 2], [1, 3], [2, 1]]

[1, 2] → [2, 1] → [1, 3]

answer = [[1, 2], [2, 1], [1, 3]]
```

```text
1 <= pairs.length <= 10^5
pairs[i].length == 2
0 <= start_i, end_i <= 10^9
start_i != end_i
no two pairs are exactly the same
there is a valid arrangement
```

---

# Core Observation — It Is an Eulerian Path

Treat each pair `[a, b]` as a **directed edge** `a → b`.

A valid arrangement uses every edge exactly once and chains head to tail. That is an **Eulerian path** in a directed graph.

Degree conditions for a directed Eulerian path:

```text
the start vertex  : out - in = 1
the end vertex    : in - out = 1
every other vertex: in = out
```

If every vertex is balanced (`in = out`), the path is an Eulerian **circuit**, so any vertex can start it.

The path must start at the vertex with `out - in = 1`. Finding that vertex first is what makes the search correct.

---

# Approach 1 — Hierholzer's Algorithm (Recursive)

### Algorithm name

This is **Hierholzer's algorithm** for finding an Eulerian path or circuit.

### Core idea

Run a DFS that **removes each edge as it uses it**. From the current vertex, follow an unused outgoing edge, and keep going until you reach a vertex with no unused outgoing edges.

That vertex is a dead end. The first dead end must be the **end** of the path. Add vertices to the result in **post-order**, when they run out of edges, then reverse the list.

Why reversing works: a vertex is added only after everything reachable from it has been added. Reversing the post-order puts each vertex before the vertices that come after it in the path.

### Walkthrough

```text
pairs = [[5, 1], [4, 5], [11, 9], [9, 4]]

graph:  5 → [1]     4 → [5]     11 → [9]     9 → [4]
in:     1:1  5:1  9:1  4:1
out:    5:1  4:1  11:1  9:1

start: out - in = 1 only at 11      → start = 11

pathForm(11)
  edge 11 → 9      pathForm(9)
    edge 9 → 4     pathForm(4)
      edge 4 → 5   pathForm(5)
        edge 5 → 1   pathForm(1)
          no edges      → add 1
        no edges        → add 5
      no edges          → add 4
    no edges            → add 9
  no edges              → add 11

traversal = [1, 5, 4, 9, 11]
reversed  = [11, 9, 4, 5, 1]

answer = [[11, 9], [9, 4], [4, 5], [5, 1]]
```

### A detour that still works

Hierholzer's algorithm can return from a dead end and splice in a cycle that was not yet used. Example 2:

```text
pairs = [[1, 2], [1, 3], [2, 1]]
graph: 1 → [2, 3]   2 → [1]
start = 1  (out 2, in 1)

pathForm(1)
  take 3 → add 3                         traversal = [3]
  take 2 → pathForm(2)
    take 1 → pathForm(1)
      no edges → add 1                   traversal = [3, 1]
    no edges → add 2                     traversal = [3, 1, 2]
  no edges → add 1                       traversal = [3, 1, 2, 1]

reversed = [1, 2, 1, 3]
answer   = [[1, 2], [2, 1], [1, 3]]
```

The dead end at `3` was added first, which is the end of the path. The cycle `1 → 2 → 1` was spliced in afterward.

### Choosing the start

```text
find a vertex with out - in = 1   → that is the start
none exists (an Eulerian circuit) → any pair's start works, e.g. pairs[0][0]
```

### State

```text
graph     : vertex → list of unused outgoing targets
in, out   : degree counts
traversal : vertices in post-order
```

### Transitions

```text
pathForm(node)
    while node has unused outgoing edges
        take one edge to neighbor, remove it from the list
        pathForm(neighbor)
    append node to traversal

main
    count degrees, build graph
    choose start
    pathForm(start)
    reverse traversal
    pair consecutive vertices
```

---

## Java — Recursive (your version)

```java
class Solution {

    private Map<Integer, List<Integer>> graph = new HashMap<>();
    private List<Integer> traversal = new ArrayList<>();

    // Hierholzer DFS: consume edges, then record the vertex in post-order.
    private void pathForm(int currentNode) {

        List<Integer> neighbors = graph.get(currentNode);

        while (neighbors != null && !neighbors.isEmpty()) {

            // Removing the edge means each pair is used exactly once.
            int neighbor = neighbors.remove(neighbors.size() - 1);
            pathForm(neighbor);
        }

        traversal.add(currentNode);
    }

    public int[][] validArrangement(int[][] pairs) {

        Map<Integer, Integer> in = new HashMap<>();
        Map<Integer, Integer> out = new HashMap<>();

        for (int[] pair : pairs) {
            int from = pair[0];
            int to = pair[1];

            graph.computeIfAbsent(from, k -> new ArrayList<>()).add(to);

            in.put(to, in.getOrDefault(to, 0) + 1);
            out.put(from, out.getOrDefault(from, 0) + 1);
        }

        // The start has one more outgoing edge than incoming.
        // If none exists, the graph is a circuit and any start works.
        int start = pairs[0][0];

        for (int vertex : graph.keySet()) {
            int inDegree = in.getOrDefault(vertex, 0);
            int outDegree = out.getOrDefault(vertex, 0);

            if (outDegree - inDegree == 1) {
                start = vertex;
                break;
            }
        }

        pathForm(start);

        // Post-order is reversed, so flip it into path order.
        Collections.reverse(traversal);

        int[][] res = new int[pairs.length][2];

        for (int i = 0; i < pairs.length; i++) {
            res[i][0] = traversal.get(i);
            res[i][1] = traversal.get(i + 1);
        }

        return res;
    }
}
```

---

## C++ — Recursive

```cpp
class Solution {
public:

    unordered_map<int, vector<int>> graph;
    vector<int> traversal;

    // Hierholzer DFS: consume edges, then record the vertex in post-order.
    void pathForm(int currentNode) {

        while (true) {

            auto it = graph.find(currentNode);

            if (it == graph.end() || it->second.empty()) {
                break;
            }

            // Removing the edge means each pair is used exactly once.
            int neighbor = it->second.back();
            it->second.pop_back();

            pathForm(neighbor);
        }

        traversal.push_back(currentNode);
    }

    vector<vector<int>> validArrangement(vector<vector<int>>& pairs) {

        unordered_map<int, int> in;
        unordered_map<int, int> out;

        for (auto& pair : pairs) {
            int from = pair[0];
            int to = pair[1];

            graph[from].push_back(to);

            in[to]++;
            out[from]++;
        }

        // The start has one more outgoing edge than incoming.
        // If none exists, the graph is a circuit and any start works.
        int start = pairs[0][0];

        for (auto& entry : graph) {
            int vertex = entry.first;

            if (out[vertex] - in[vertex] == 1) {
                start = vertex;
                break;
            }
        }

        pathForm(start);

        // Post-order is reversed, so flip it into path order.
        reverse(traversal.begin(), traversal.end());

        vector<vector<int>> res;

        for (int i = 0; i < (int)pairs.size(); i++) {
            res.push_back({traversal[i], traversal[i + 1]});
        }

        return res;
    }
};
```

---

# Approach 2 — Hierholzer's Algorithm (Iterative) ⭐

### Why iterate

The recursive version goes as deep as the longest chain of edges. With up to `10^5` pairs in a single chain, that depth can exceed the default Java thread stack and throw a `StackOverflowError`. The same logic written with an explicit stack has no such limit.

### Core idea

Replace the call stack with a stack of vertices:

```text
peek the top vertex u
    if u has an unused outgoing edge  → take it, push its target
    otherwise                         → pop u and append it to the path
```

The path is built in post-order exactly as before, so the final reversal is the same.

### Walkthrough

```text
pairs = [[5, 1], [4, 5], [11, 9], [9, 4]]
start = 11

stack   path
[11]     []        11 has edge → push 9
[11, 9]  []        9 has edge  → push 4
[11, 9, 4]         4 has edge  → push 5
[11,9,4,5]         5 has edge  → push 1
[11,9,4,5,1]       1 has none  → pop 1
[11,9,4,5]  [1]    5 has none  → pop 5
[11,9,4]    [1,5]  4 has none  → pop 4
[11,9]      [1,5,4]            → pop 9
[11]        [1,5,4,9]          → pop 11
[]          [1,5,4,9,11]

reversed → [11, 9, 4, 5, 1]
```

---

## Java — Iterative

```java
class Solution {

    public int[][] validArrangement(int[][] pairs) {

        Map<Integer, Integer> in = new HashMap<>();
        Map<Integer, Integer> out = new HashMap<>();
        Map<Integer, Deque<Integer>> adj = new HashMap<>();

        for (int[] pair : pairs) {
            int from = pair[0];
            int to = pair[1];

            adj.computeIfAbsent(from, k -> new ArrayDeque<>()).push(to);

            out.merge(from, 1, Integer::sum);
            in.merge(to, 1, Integer::sum);
        }

        int start = pairs[0][0];

        for (int vertex : adj.keySet()) {
            if (out.getOrDefault(vertex, 0) - in.getOrDefault(vertex, 0) == 1) {
                start = vertex;
                break;
            }
        }

        Deque<Integer> stack = new ArrayDeque<>();
        List<Integer> path = new ArrayList<>();

        stack.push(start);

        while (!stack.isEmpty()) {

            int u = stack.peek();
            Deque<Integer> neighbors = adj.get(u);

            if (neighbors != null && !neighbors.isEmpty()) {
                // Use one unused edge and walk forward.
                stack.push(neighbors.pop());
            } else {
                // Dead end: this vertex belongs in the post-order.
                path.add(stack.pop());
            }
        }

        Collections.reverse(path);

        int[][] res = new int[pairs.length][2];

        for (int i = 0; i < pairs.length; i++) {
            res[i][0] = path.get(i);
            res[i][1] = path.get(i + 1);
        }

        return res;
    }
}
```

---

## C++ — Iterative

```cpp
class Solution {
public:

    vector<vector<int>> validArrangement(vector<vector<int>>& pairs) {

        unordered_map<int, vector<int>> adj;
        unordered_map<int, int> in;
        unordered_map<int, int> out;

        for (auto& pair : pairs) {
            int from = pair[0];
            int to = pair[1];

            adj[from].push_back(to);

            out[from]++;
            in[to]++;
        }

        int start = pairs[0][0];

        for (auto& entry : adj) {
            int vertex = entry.first;

            if (out[vertex] - in[vertex] == 1) {
                start = vertex;
                break;
            }
        }

        vector<int> stack = {start};
        vector<int> path;

        while (!stack.empty()) {

            int u = stack.back();

            if (!adj[u].empty()) {
                // Use one unused edge and walk forward.
                int v = adj[u].back();
                adj[u].pop_back();
                stack.push_back(v);
            } else {
                // Dead end: this vertex belongs in the post-order.
                path.push_back(u);
                stack.pop_back();
            }
        }

        reverse(path.begin(), path.end());

        vector<vector<int>> res;

        for (int i = 0; i < (int)pairs.size(); i++) {
            res.push_back({path[i], path[i + 1]});
        }

        return res;
    }
};
```

---

# Complexity

Let `V` be the number of distinct vertices and `E = pairs.length`.

```text
Time  : O(V + E)   each edge is taken once, each vertex is finished once
Space : O(V + E)   the graph, the degree maps, and the stack or recursion
```

The recursive version uses `O(E)` call-stack depth in the worst case. The iterative version keeps the same bound on an explicit stack, but avoids the language's call stack limit.

---

# Why the Start Vertex Matters

```text
if you start at a vertex with in > out
    the walk gets stuck early and the path is incomplete

start at out - in = 1
    the first dead end is the path's end, and everything is used
```

---

# Pattern Recognition

```text
Chain pairs head to tail, each pair used exactly once
        ↓
Pairs are directed edges, so this is an Eulerian path
        ↓
Check degrees: one vertex with out - in = 1 is the start
        ↓
Hierholzer: walk until stuck, record in post-order, reverse
```

### Remember this trigger:

> **Arrange pairs or edges into one chain using each exactly once → Eulerian path. Start at the vertex with `out - in = 1` (or any vertex for a circuit), run Hierholzer's DFS that consumes edges, record vertices in post-order, then reverse.**

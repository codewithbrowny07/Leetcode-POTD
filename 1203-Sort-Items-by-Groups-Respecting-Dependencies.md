# LeetCode 1203 — Sort Items by Groups Respecting Dependencies

## Problem

There are `n` items, numbered `0` to `n - 1`. Each item belongs to at most one of `m` groups.

```text
group[i]       group of item i, or -1 when item i belongs to no group
beforeItems[i] items that must appear before item i in the final order
```

Return any sorted list of the items such that

1. Items of the same group sit **next to each other**.
2. Every item appears **after** all of its `beforeItems`.

Return an empty array when no such order exists.

Example:

```text
n = 8, m = 2
group       = [-1, -1, 1, 0, 0, 1, 0, -1]
beforeItems = [[], [6], [5], [6], [3, 6], [], [], []]

one valid answer = [6, 3, 4, 5, 2, 0, 7, 1]
```

```text
n = 8, m = 2
group       = [-1, -1, 1, 0, 0, 1, 0, -1]
beforeItems = [[], [6], [5], [6], [3], [], [4], []]

3 → 4 → 6 → 3 forms a cycle

answer = []
```

```text
1 <= m <= n <= 3 * 10^4
group.length == beforeItems.length == n
-1 <= group[i] <= m - 1
0 <= beforeItems[i].length <= n - 1
0 <= beforeItems[i][j] <= n - 1
i != beforeItems[i][j]
beforeItems[i] has no duplicates
```

---

# Approach — Two-Level Topological Sort

### Core idea

Two kinds of ordering are in play:

```text
between items       beforeItems says which item comes first
between groups      a group must stay contiguous, so groups are ordered as whole blocks
```

Solve each one with its own topological sort and combine the results.

**Step 1 — Give every ungrouped item its own group.**
An item with `group = -1` has no neighbors it must stay next to. Treating it as a group of one removes the special case, and `m` grows to count the new groups.

**Step 2 — Build two graphs.**
For every dependency `prev → curr`:

```text
item graph       prev → curr                                 always
group graph      group[prev] → group[curr]                   only when the groups differ
```

A dependency inside one group is handled by the item order alone. A dependency across groups also forces the whole group of `prev` to come before the whole group of `curr`.

**Step 3 — Run Kahn's algorithm on both.**
Kahn's algorithm repeatedly removes nodes with indegree `0`. When fewer than all nodes are removed, a cycle blocks the rest. Either graph having a cycle makes the answer impossible, so check both sizes.

**Step 4 — Combine.**
Walk the groups in group-topological order. For each group, emit its items in item-topological order.

```text
groups in the order  g0 g1 g2 ...
items inside each group follow the global item order
```

The result keeps every group contiguous. A cross-group dependency is respected by the group order, and an in-group dependency is respected by the item order.

### Why duplicate group edges are fine

Two items can create the same group edge more than once. Each edge increments `groupIndegree` once, and each edge is stored once in the adjacency list, so Kahn's algorithm decrements it once per stored edge. The counts stay consistent.

### Walkthrough

```text
n = 8, m = 2
group       = [-1, -1, 1, 0, 0, 1, 0, -1]
beforeItems = [[], [6], [5], [6], [3, 6], [], [], []]
```

Ungrouped items `0`, `1`, `7` receive new groups `2`, `3`, `4`:

```text
item   0  1  2  3  4  5  6  7
group  2  3  1  0  0  1  0  4
```

Item dependencies:

```text
6 → 1     5 → 2     6 → 3     3 → 4     6 → 4
```

Group dependencies (only when groups differ):

```text
6 → 1   group 0 → group 3     added
5 → 2   group 1 → group 1     skipped
6 → 3   group 0 → group 0     skipped
3 → 4   group 0 → group 0     skipped
6 → 4   group 0 → group 0     skipped
```

Item topological order:

```text
queue starts with 0, 5, 6, 7
order = 0, 5, 6, 7, 2, 1, 3, 4
```

Group topological order:

```text
queue starts with 0, 1, 2, 4      (group 3 waits for group 0)
order = 0, 1, 2, 4, 3
```

Group items in item order:

```text
group 0 : 6, 3, 4
group 1 : 5, 2
group 2 : 0
group 3 : 1
group 4 : 7
```

Final answer, following the group order `0, 1, 2, 4, 3`:

```text
[6, 3, 4, 5, 2, 0, 7, 1]
```

Check: `6` before `1`, `5` before `2`, `6` before `3`, `3` before `4`, `6` before `4`, and every group is contiguous. Any valid order is accepted, so other answers also pass.

### State

```text
group[i]               group of item i, after ungrouped items receive their own
itemGraph, itemIndegree
groupGraph, groupIndegree
sortedItems            topological order of the items
sortedGroups           topological order of the groups
groupedItems           group → its items in item order
```

### Transitions

```text
assign group ids to every item with group == -1
for each dependency prev → curr
    add the item edge
    add the group edge when the two groups differ
sortedItems  = Kahn(item graph)
sortedGroups = Kahn(group graph)
if either order is shorter than its node count → return empty
bucket sortedItems by group
answer = concatenation of the buckets in sortedGroups order
```

---

## Java

```java
class Solution {

    public int[] sortItems(int n, int m, int[] group, List<List<Integer>> beforeItems) {

        // 1. Every ungrouped item becomes a group of its own.
        for (int i = 0; i < n; i++) {
            if (group[i] == -1) {
                group[i] = m++;
            }
        }

        // 2. Two graphs: items and groups.
        Map<Integer, List<Integer>> itemGraph = new HashMap<>();
        Map<Integer, List<Integer>> groupGraph = new HashMap<>();

        int[] itemIndegree = new int[n];
        int[] groupIndegree = new int[m];

        for (int i = 0; i < n; i++) {
            itemGraph.put(i, new ArrayList<>());
        }

        for (int i = 0; i < m; i++) {
            groupGraph.put(i, new ArrayList<>());
        }

        // 3. Build both dependency graphs.
        for (int curr = 0; curr < n; curr++) {

            for (int prev : beforeItems.get(curr)) {

                // prev must come before curr.
                itemGraph.get(prev).add(curr);
                itemIndegree[curr]++;

                // A cross-group dependency orders the two groups as blocks.
                int prevGroup = group[prev];
                int currGroup = group[curr];

                if (prevGroup != currGroup) {
                    groupGraph.get(prevGroup).add(currGroup);
                    groupIndegree[currGroup]++;
                }
            }
        }

        // 4. Topological order of items and of groups.
        List<Integer> sortedItems = topoSort(itemGraph, itemIndegree);
        List<Integer> sortedGroups = topoSort(groupGraph, groupIndegree);

        // 5. A shorter order means a cycle blocked some nodes.
        if (sortedItems.size() != n || sortedGroups.size() != m) {
            return new int[0];
        }

        // 6. Bucket items by group, keeping the item order.
        Map<Integer, List<Integer>> groupedItems = new HashMap<>();

        for (int item : sortedItems) {
            int groupId = group[item];

            groupedItems
                .computeIfAbsent(groupId, k -> new ArrayList<>())
                .add(item);
        }

        // 7. Emit the groups in group order.
        List<Integer> answer = new ArrayList<>();

        for (int groupId : sortedGroups) {
            answer.addAll(groupedItems.getOrDefault(groupId, new ArrayList<>()));
        }

        return answer.stream()
                     .mapToInt(Integer::intValue)
                     .toArray();
    }

    // Kahn's algorithm: repeatedly remove nodes with indegree 0.
    private List<Integer> topoSort(Map<Integer, List<Integer>> graph, int[] indegree) {

        Queue<Integer> queue = new LinkedList<>();

        for (int i = 0; i < indegree.length; i++) {
            if (indegree[i] == 0) {
                queue.offer(i);
            }
        }

        List<Integer> order = new ArrayList<>();

        while (!queue.isEmpty()) {

            int node = queue.poll();
            order.add(node);

            for (int neighbor : graph.get(node)) {

                indegree[neighbor]--;

                if (indegree[neighbor] == 0) {
                    queue.offer(neighbor);
                }
            }
        }

        return order;
    }
}
```

---

## C++

```cpp
class Solution {
public:

    vector<int> sortItems(int n, int m, vector<int>& group, vector<vector<int>>& beforeItems) {

        // 1. Every ungrouped item becomes a group of its own.
        for (int i = 0; i < n; i++) {
            if (group[i] == -1) {
                group[i] = m++;
            }
        }

        // 2. Two graphs: items and groups.
        vector<vector<int>> itemGraph(n);
        vector<vector<int>> groupGraph(m);

        vector<int> itemIndegree(n, 0);
        vector<int> groupIndegree(m, 0);

        // 3. Build both dependency graphs.
        for (int curr = 0; curr < n; curr++) {

            for (int prev : beforeItems[curr]) {

                // prev must come before curr.
                itemGraph[prev].push_back(curr);
                itemIndegree[curr]++;

                // A cross-group dependency orders the two groups as blocks.
                int prevGroup = group[prev];
                int currGroup = group[curr];

                if (prevGroup != currGroup) {
                    groupGraph[prevGroup].push_back(currGroup);
                    groupIndegree[currGroup]++;
                }
            }
        }

        // 4. Topological order of items and of groups.
        vector<int> sortedItems = topoSort(itemGraph, itemIndegree);
        vector<int> sortedGroups = topoSort(groupGraph, groupIndegree);

        // 5. A shorter order means a cycle blocked some nodes.
        if ((int)sortedItems.size() != n || (int)sortedGroups.size() != m) {
            return {};
        }

        // 6. Bucket items by group, keeping the item order.
        vector<vector<int>> groupedItems(m);

        for (int item : sortedItems) {
            groupedItems[group[item]].push_back(item);
        }

        // 7. Emit the groups in group order.
        vector<int> answer;

        for (int groupId : sortedGroups) {
            for (int item : groupedItems[groupId]) {
                answer.push_back(item);
            }
        }

        return answer;
    }

private:

    // Kahn's algorithm: repeatedly remove nodes with indegree 0.
    vector<int> topoSort(vector<vector<int>>& graph, vector<int>& indegree) {

        queue<int> q;

        for (int i = 0; i < (int)indegree.size(); i++) {
            if (indegree[i] == 0) {
                q.push(i);
            }
        }

        vector<int> order;

        while (!q.empty()) {

            int node = q.front();
            q.pop();
            order.push_back(node);

            for (int neighbor : graph[node]) {

                indegree[neighbor]--;

                if (indegree[neighbor] == 0) {
                    q.push(neighbor);
                }
            }
        }

        return order;
    }
};
```

---

# Complexity

Let `E` be the total number of entries in `beforeItems`.

```text
Time  : O(n + m + E)
Space : O(n + m + E)
```

After step 1, the group count is at most `m + n`, so `m` stays within a constant multiple of `n`. Each edge is added once to the item graph and at most once to the group graph. Each topological sort visits every node and edge once.

---

# Pattern Recognition

```text
Items with dependencies, and items that must stay contiguous in groups
        ↓
Two layers of ordering: items, and groups as blocks
        ↓
Give ungrouped items their own group
        ↓
Topological sort the groups and the items separately
        ↓
Either sort shorter than its node count → cycle → empty answer
        ↓
Emit groups in group order, items inside each group in item order
```

### Remember this trigger:

> **Dependencies plus "keep each group together" → run Kahn's algorithm twice, once on items and once on groups. Add a group edge only for cross-group dependencies, and emit each group's items in the item order, following the group order.**

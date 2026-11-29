# LeetCode 2076 — Process Restricted Friend Requests

## Problem

There are `n` people, numbered `0` to `n - 1`.

`restrictions[i] = [x, y]` means person `x` and person `y` must **never** become friends, directly or through a chain of friends.

`requests[j] = [u, v]` is a friend request between `u` and `v`. Process the requests in order.

A request **succeeds** when befriending `u` and `v` does not break any restriction. A successful request makes `u` and `v` friends for the rest of the process. A request between two people who are already friends (directly or indirectly) also succeeds.

Return a boolean array where `result[j]` says whether request `j` succeeded.

Example:

```text
n = 3
restrictions = [[0, 1]]
requests     = [[0, 2], [2, 1]]

request [0, 2]  → allowed, 0 and 2 become friends
request [2, 1]  → 1 would join 0 through 2, and 0 and 1 are restricted → rejected

result = [true, false]
```

```text
n = 5
restrictions = [[0, 1], [1, 2], [2, 3]]
requests     = [[0, 4], [1, 2], [3, 1], [3, 4]]

[0, 4]  allowed                              groups: {0,4} {1} {2} {3}
[1, 2]  restriction [1, 2]                   rejected
[3, 1]  allowed                              groups: {0,4} {1,3} {2}
[3, 4]  merges {1,3} with {0,4}, and 0-1 is restricted → rejected

result = [true, false, true, false]
```

```text
2 <= n <= 1000
1 <= restrictions.length <= 1000
1 <= requests.length <= 1000
```

---

# Approach — Union-Find with a Restriction Scan

### Core idea

Friendship is transitive for this problem: a chain of friends puts people in the same group. Union-Find stores those groups.

A restriction `[x, y]` forbids a group containing `x` and a group containing `y` from ever merging. A request `[u, v]` merges the group of `u` with the group of `v`, so it breaks a restriction exactly when

```text
group(x) == group(u) and group(y) == group(v)
or
group(x) == group(v) and group(y) == group(u)
```

for some restriction `[x, y]`.

For each request:

```text
rootU == rootV               already in one group → succeed, nothing to merge
otherwise
    scan every restriction
        if it links the two groups → reject
    no restriction links them → union(u, v) and succeed
```

A rejected request leaves the groups unchanged. A successful request merges them, and later requests see the larger groups.

### Walkthrough

```text
n = 5
restrictions = [[0,1], [1,2], [2,3]]

[0, 4]
  rootU = 0, rootV = 4
  restriction [0,1] → roots (0,1)  versus (0,4)    no
  restriction [1,2] → roots (1,2)  versus (0,4)    no
  restriction [2,3] → roots (2,3)  versus (0,4)    no
  union → {0,4}

[1, 2]
  rootU = 1, rootV = 2
  restriction [1,2] → roots (1,2) match → reject

[3, 1]
  rootU = 3, rootV = 1
  no restriction pairs group(3) with group(1) → union → {1,3}

[3, 4]
  rootU = group{1,3}, rootV = group{0,4}
  restriction [0,1] → group{0,4} with group{1,3} → reject
```

### State

```text
parent[x] : parent of x in the Union-Find forest
rank[x]   : height bound for the tree rooted at x
```

### Transitions

```text
findParent(x)   follow parents to the root, compressing the path
union(x, y)     attach the lower-rank root under the higher-rank root

for each request [u, v]
    if findParent(u) != findParent(v)
        for each restriction [x, y]
            if it connects the group of u with the group of v → reject
    if not rejected → union(u, v)
    result = not rejected
```

---

## Java

```java
class Solution {

    int[] parent;
    int[] rank;

    public boolean[] friendRequests(int n, int[][] restrictions, int[][] requests) {

        parent = new int[n];
        rank = new int[n];

        for (int i = 0; i < n; i++) {
            parent[i] = i;
        }

        boolean[] result = new boolean[requests.length];

        for (int i = 0; i < requests.length; i++) {

            int u = requests[i][0];
            int v = requests[i][1];

            int rootU = findParent(u);
            int rootV = findParent(v);

            boolean con = true;

            // Already in one group → the request is always fine.
            if (rootU != rootV) {

                for (int[] restriction : restrictions) {

                    int rootX = findParent(restriction[0]);
                    int rootY = findParent(restriction[1]);

                    // Merging u's group with v's group would join a restricted pair.
                    if ((rootX == rootU && rootY == rootV) || (rootX == rootV && rootY == rootU)) {
                        con = false;
                        break;
                    }
                }
            }

            if (con) {
                union(u, v);
            }

            result[i] = con;
        }

        return result;
    }

    int findParent(int x) {

        if (x == parent[x]) {
            return x;
        }

        // Path compression.
        return parent[x] = findParent(parent[x]);
    }

    void union(int x, int y) {

        int xParent = findParent(x);
        int yParent = findParent(y);

        if (xParent == yParent) {
            return;
        }

        // Union by rank.
        if (rank[xParent] > rank[yParent]) {
            parent[yParent] = xParent;
        } else if (rank[xParent] < rank[yParent]) {
            parent[xParent] = yParent;
        } else {
            parent[xParent] = yParent;
            rank[yParent]++;
        }
    }
}
```

---

## C++

```cpp
class Solution {
public:

    vector<int> parent;
    vector<int> rnk;

    int findParent(int x) {

        if (x == parent[x]) {
            return x;
        }

        // Path compression.
        return parent[x] = findParent(parent[x]);
    }

    void unite(int x, int y) {

        int xParent = findParent(x);
        int yParent = findParent(y);

        if (xParent == yParent) {
            return;
        }

        // Union by rank.
        if (rnk[xParent] > rnk[yParent]) {
            parent[yParent] = xParent;
        } else if (rnk[xParent] < rnk[yParent]) {
            parent[xParent] = yParent;
        } else {
            parent[xParent] = yParent;
            rnk[yParent]++;
        }
    }

    vector<bool> friendRequests(int n, vector<vector<int>>& restrictions, vector<vector<int>>& requests) {

        parent.resize(n);
        rnk.assign(n, 0);

        for (int i = 0; i < n; i++) {
            parent[i] = i;
        }

        vector<bool> result(requests.size());

        for (int i = 0; i < (int)requests.size(); i++) {

            int u = requests[i][0];
            int v = requests[i][1];

            int rootU = findParent(u);
            int rootV = findParent(v);

            bool con = true;

            // Already in one group → the request is always fine.
            if (rootU != rootV) {

                for (auto& restriction : restrictions) {

                    int rootX = findParent(restriction[0]);
                    int rootY = findParent(restriction[1]);

                    // Merging u's group with v's group would join a restricted pair.
                    if ((rootX == rootU && rootY == rootV) || (rootX == rootV && rootY == rootU)) {
                        con = false;
                        break;
                    }
                }
            }

            if (con) {
                unite(u, v);
            }

            result[i] = con;
        }

        return result;
    }
};
```

---

# Complexity

Let `q = requests.length` and `m = restrictions.length`.

```text
Time  : O(n + q · m · α(n))
Space : O(n)
```

Every request scans every restriction in the worst case, and each scan step performs two `findParent` calls. With path compression and union by rank, a `findParent` costs `α(n)` amortized, which is below `5` for any `n` in the constraints.

The pasted `O(n^2)` is the same order of magnitude here, because `n`, `q` and `m` are all at most `1000`. The bound that follows from the code is `O(q · m · α(n))`, which is about `10^6` operations at the limits.

---

# Pattern Recognition

```text
Merge groups over time, but some pairs must stay separate
        ↓
Union-Find for the groups
        ↓
Before each merge, ask whether any forbidden pair sits across the two groups
        ↓
Reject if so, otherwise union
```

### Remember this trigger:

> **Friend requests with forbidden pairs → Union-Find, and before `union(u, v)` check every restriction `[x, y]` for `group(x), group(y)` equal to `group(u), group(v)` in either order. Reject on a match, otherwise merge.**

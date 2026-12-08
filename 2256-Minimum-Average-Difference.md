# LeetCode 2256 — Minimum Average Difference

## Problem

You are given a 0-indexed integer array `nums` of length `n`.

The **average difference** at index `i` is

```text
| average of the first i + 1 elements  -  average of the last n - i - 1 elements |
```

Both averages are rounded **down** (integer division). When there are no elements on the right (`i = n - 1`), the right average is `0`.

Return the index with the **minimum** average difference. If several indices tie, return the **smallest** one.

Example:

```text
nums = [2, 5, 3, 9, 5, 3]      total = 27

i = 0   left 2/1 = 2    right 25/5 = 5    diff 3
i = 1   left 7/2 = 3    right 20/4 = 5    diff 2
i = 2   left 10/3 = 3   right 17/3 = 5    diff 2
i = 3   left 19/4 = 4   right 8/2 = 4     diff 0   ← minimum
i = 4   left 24/5 = 4   right 3/1 = 3     diff 1
i = 5   left 27/6 = 4   right 0           diff 4

answer = 3
```

```text
nums = [0]

i = 0   left 0    right 0    diff 0

answer = 0
```

```text
1 <= nums.length <= 10^5
0 <= nums[i] <= 10^5
```

---

# Approach — Total Sum + Running Prefix Sum

### Core idea

The left average at `i` needs the sum of the first `i + 1` elements, and the right average needs the sum of the rest. Recomputing either sum for every `i` is `O(n^2)`.

Keep two numbers instead:

```text
totalSum    sum of the whole array, computed once
prefixSum   sum of nums[0..i], updated as i moves right
```

Then at every index:

```text
leftSum   = prefixSum
rightSum  = totalSum - prefixSum
leftAvg   = leftSum / (i + 1)
rightAvg  = rightSum / (n - i - 1)       0 when i = n - 1
diff      = |leftAvg - rightAvg|
```

Each index costs `O(1)`. Track the smallest `diff` and its index.

### Why `long`

The sums can reach

```text
10^5 elements * 10^5 value = 10^10
```

which does not fit in an `int`. `totalSum`, `prefixSum`, and the averages use `long`.

### Ties

The check is a strict `diff < minDiff`. An equal difference at a later index does not replace the stored one, so the smallest index wins.

### Last index

At `i = n - 1`, the divisor `n - i - 1` is `0`. The code returns `0` for the right average before dividing, which matches the problem's rule.

### Walkthrough

```text
nums = [2, 5, 3, 9, 5, 3]
totalSum = 27

i = 0   prefix = 2     left = 2 / 1 = 2     right = (27 - 2) / 5 = 5    diff 3   minDiff = 3, idx 0
i = 1   prefix = 7     left = 7 / 2 = 3     right = 20 / 4 = 5          diff 2   minDiff = 2, idx 1
i = 2   prefix = 10    left = 10 / 3 = 3    right = 17 / 3 = 5          diff 2   not smaller
i = 3   prefix = 19    left = 19 / 4 = 4    right = 8 / 2 = 4           diff 0   minDiff = 0, idx 3
i = 4   prefix = 24    left = 24 / 5 = 4    right = 3 / 1 = 3           diff 1   not smaller
i = 5   prefix = 27    left = 27 / 6 = 4    right = 0                   diff 4   not smaller

answer = 3
```

Index `2` ties index `1` at `2`, and `1` keeps the answer.

### State

```text
totalSum  : sum of all elements
prefixSum : sum of nums[0..i]
minDiff   : smallest average difference seen
minIdx    : index of that smallest difference
```

### Transitions

```text
totalSum = sum of nums

for i = 0 .. n - 1
    prefixSum += nums[i]
    leftAvg  = prefixSum / (i + 1)
    rightAvg = i == n - 1 ? 0 : (totalSum - prefixSum) / (n - i - 1)
    diff = |leftAvg - rightAvg|
    if diff < minDiff
        minDiff = diff, minIdx = i

return minIdx
```

---

## Java

```java
class Solution {
    public int minimumAverageDifference(int[] nums) {

        int n = nums.length;

        // Sums reach 10^5 * 10^5 = 10^10, so use long.
        long totalSum = 0;
        for (int num : nums) {
            totalSum += num;
        }

        long prefixSum = 0;
        long minDiff = Long.MAX_VALUE;
        int minIdx = 0;

        for (int i = 0; i < n; i++) {

            prefixSum += nums[i];

            long leftAvg = prefixSum / (i + 1);

            // No elements on the right at the last index, so its average is 0.
            long rightAvg = (i == n - 1)
                    ? 0
                    : (totalSum - prefixSum) / (n - i - 1);

            long diff = Math.abs(leftAvg - rightAvg);

            // Strict comparison keeps the smallest index on a tie.
            if (diff < minDiff) {
                minDiff = diff;
                minIdx = i;
            }
        }

        return minIdx;
    }
}
```

---

## C++

```cpp
class Solution {
public:

    int minimumAverageDifference(vector<int>& nums) {

        int n = nums.size();

        // Sums reach 10^5 * 10^5 = 10^10, so use long long.
        long long totalSum = 0;
        for (int num : nums) {
            totalSum += num;
        }

        long long prefixSum = 0;
        long long minDiff = LLONG_MAX;
        int minIdx = 0;

        for (int i = 0; i < n; i++) {

            prefixSum += nums[i];

            long long leftAvg = prefixSum / (i + 1);

            // No elements on the right at the last index, so its average is 0.
            long long rightAvg = (i == n - 1)
                    ? 0
                    : (totalSum - prefixSum) / (n - i - 1);

            long long diff = llabs(leftAvg - rightAvg);

            // Strict comparison keeps the smallest index on a tie.
            if (diff < minDiff) {
                minDiff = diff;
                minIdx = i;
            }
        }

        return minIdx;
    }
};
```

---

# Complexity

Let `n = nums.length`.

```text
Time  : O(n)    one pass for the total, one pass for the answer
Space : O(1)    a few long values
```

---

# Pattern Recognition

```text
Need sums or averages of a prefix and the matching suffix at every index
        ↓
Compute the total once
        ↓
Keep a running prefix sum, and take suffix = total - prefix
        ↓
Use long for the sums, and take care of the empty-suffix case
```

### Remember this trigger:

> **Compare the left part and the right part at every split → total sum once, running prefix sum, suffix = total - prefix. Use `long`, treat the empty right side as `0`, and use a strict `<` so ties keep the smallest index.**

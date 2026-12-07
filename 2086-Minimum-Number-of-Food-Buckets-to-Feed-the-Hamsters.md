# LeetCode 2086 — Minimum Number of Food Buckets to Feed the Hamsters

## Problem

You are given a string `hamsters` made of two characters:

```text
'H'   a hamster
'.'   an empty spot
```

You may place a food bucket on any empty spot. A hamster is **fed** when there is a bucket at the spot directly to its left or directly to its right.

Return the minimum number of buckets that feeds every hamster. If no placement feeds them all, return `-1`.

Example:

```text
hamsters = "H..H"

bucket at index 1 feeds the hamster at 0
bucket at index 2 feeds the hamster at 3

answer = 2
```

```text
hamsters = ".H.H."

one bucket at index 2 feeds both hamsters

answer = 1
```

```text
hamsters = ".HHH."

the hamster at index 2 has a hamster on each side, so no spot can reach it

answer = -1
```

```text
1 <= hamsters.length <= 10^5
hamsters[i] is either 'H' or '.'
```

---

# Approach — Greedy, Left to Right, Prefer the Right Spot

### Core idea

Scan from left to right. When a hamster has no bucket on its left yet, it needs one, and there are two candidate spots: right (`i + 1`) or left (`i - 1`).

**Prefer the right spot.** A bucket on the right can also feed the next hamster at `i + 2`. A bucket on the left at `i - 1` could only help the hamster at `i - 2`, and that hamster was already handled earlier in the scan. Right is never worse than left, so the greedy choice is safe.

For a hamster at index `i`:

```text
left spot has a bucket    already fed → continue
right spot is empty       place a bucket at i + 1, count it, and skip ahead
left spot is empty        place a bucket at i - 1, count it
neither spot is available return -1
```

After a bucket goes to `i + 1`, the next two positions need no work:

```text
i + 1   the bucket itself
i + 2   fed by that bucket if it is a hamster, nothing to do if it is empty
```

The code adds `2` to `i`, and the loop's own `i++` makes it three, so the scan continues at `i + 3`.

### Why `-1` happens

A hamster is stuck when it cannot reach an empty neighbor:

```text
left is a hamster or the border, right is a hamster or the border
```

That covers `"H"`, `"HH"`, and any `HHH` run. The code reaches the final `else` only in those cases.

### Walkthrough

```text
hamsters = "H.HH.H"
index      0 1 2 3 4 5

i = 0   H    left: none      right '.' → bucket at 1, count = 1, jump to i = 3
             (index 2 is a hamster fed by the bucket at 1)

i = 3   H    left is 'H' (not a bucket)
             right '.' → bucket at 4, count = 2, jump past the end
             (index 5 is a hamster fed by the bucket at 4)

answer = 2
```

```text
hamsters = "H..H"

i = 0   H    right '.' → bucket at 1, count = 1, jump to i = 3
i = 3   H    left is '.', not a bucket
             no right spot (end of string)
             left '.' → bucket at 2, count = 2

answer = 2
```

```text
hamsters = ".HHH."

i = 1   H    left '.' , right is 'H' → place on the left at 0, count = 1
i = 2   H    left is 'H', right is 'H', no empty neighbor → return -1
```

### State

```text
arr     : the string as a character array, '#' marks a bucket
foodCnt : buckets placed so far
i       : current index
```

### Transitions

```text
for each index i with arr[i] == 'H'
    if arr[i - 1] == '#'          continue
    if arr[i + 1] == '.'          arr[i + 1] = '#', foodCnt++, skip i + 1 and i + 2
    else if arr[i - 1] == '.'     arr[i - 1] = '#', foodCnt++
    else                          return -1
return foodCnt
```

---

## Java

```java
class Solution {
    public int minimumBuckets(String hamsters) {

        int n = hamsters.length();
        int foodCnt = 0;

        char[] arr = hamsters.toCharArray();

        for (int i = 0; i < n; i++) {

            if (arr[i] == 'H') {

                // A bucket on the left already feeds this hamster.
                if (i - 1 >= 0 && arr[i - 1] == '#') {
                    continue;
                }

                // Prefer the right spot: it can also feed the hamster at i + 2.
                if (i + 1 < n && arr[i + 1] == '.') {
                    arr[i + 1] = '#';
                    foodCnt++;
                    // Skip i + 1 (the bucket) and i + 2 (already fed or empty).
                    i += 2;
                }
                // Fall back to the left spot.
                else if (i - 1 >= 0 && arr[i - 1] == '.') {
                    arr[i - 1] = '#';
                    foodCnt++;
                }
                // No empty neighbor, so this hamster cannot be fed.
                else {
                    return -1;
                }
            }
        }

        return foodCnt;
    }
}
```

---

## C++

```cpp
class Solution {
public:

    int minimumBuckets(string hamsters) {

        int n = hamsters.size();
        int foodCnt = 0;

        for (int i = 0; i < n; i++) {

            if (hamsters[i] == 'H') {

                // A bucket on the left already feeds this hamster.
                if (i - 1 >= 0 && hamsters[i - 1] == '#') {
                    continue;
                }

                // Prefer the right spot: it can also feed the hamster at i + 2.
                if (i + 1 < n && hamsters[i + 1] == '.') {
                    hamsters[i + 1] = '#';
                    foodCnt++;
                    // Skip i + 1 (the bucket) and i + 2 (already fed or empty).
                    i += 2;
                }
                // Fall back to the left spot.
                else if (i - 1 >= 0 && hamsters[i - 1] == '.') {
                    hamsters[i - 1] = '#';
                    foodCnt++;
                }
                // No empty neighbor, so this hamster cannot be fed.
                else {
                    return -1;
                }
            }
        }

        return foodCnt;
    }
};
```

---

# Complexity

Let `n = hamsters.length()`.

```text
Time  : O(n)   one pass, each index is visited at most once
Space : O(n)   Java copies the string into a character array
```

The pasted `O(n)` time and `O(n)` space are both right. The `O(n)` space comes only from `toCharArray`. In C++ the string is passed by value, which is the same copy. Reading the original string and tracking the index of the last bucket would reduce extra space to `O(1)`.

---

# Pattern Recognition

```text
Cover every hamster with a bucket on an adjacent spot
        ↓
Scan left to right, handle a hamster only when it is not yet fed
        ↓
Place the bucket on the right: it can still help the next hamster
        ↓
Use the left spot only when the right is blocked
        ↓
No empty neighbor on either side → -1
```

### Remember this trigger:

> **Cover items with the fewest helpers placed on adjacent cells → greedy left to right. When a hamster is unfed, put the bucket on its right so it can reach the next hamster too, and fall back to the left only if the right is blocked.**

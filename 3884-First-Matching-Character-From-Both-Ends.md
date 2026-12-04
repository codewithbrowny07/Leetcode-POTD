# LeetCode 3884 — First Matching Character From Both Ends

## Problem

You are given a string `s` of length `n` made of lowercase English letters.

Return the smallest index `i` such that

```text
s[i] == s[n - i - 1]
```

If no such index exists, return `-1`.

Example:

```text
s = "abcacbd"        n = 7

i = 0   s[0] = a   s[6] = d   no
i = 1   s[1] = b   s[5] = b   yes

answer = 1
```

```text
s = "abc"            n = 3

i = 0   s[0] = a   s[2] = c   no
i = 1   s[1] = b   s[1] = b   yes (the middle character matches itself)

answer = 1
```

```text
s = "abcdab"         n = 6

i = 0   a vs b   no
i = 1   b vs a   no
i = 2   c vs d   no

answer = -1
```

---

# Approach — Compare Mirror Positions, Left Half Only

### Core idea

Index `i` and index `n - 1 - i` are mirror positions. Walk `i` from the left end and compare each character with its mirror. The first match is the smallest valid `i`.

Only the left half needs checking. Look at the pair `(i, n - 1 - i)`:

```text
for i > (n - 1) / 2, the mirror n - 1 - i is smaller than i
that same pair was already compared when the loop stood on n - 1 - i
```

The loop runs for `i = 0 .. (n - 1) / 2` using integer division.

```text
n odd    last i is the middle index, compared with itself
n even   last i is the last index of the left half
```

### The middle character always matches

When `n` is odd, the middle index `m = (n - 1) / 2` satisfies `n - 1 - m = m`. The character equals itself, so the loop stops at `m` at the latest. A string of odd length never returns `-1`.

An even-length string can return `-1`, as in `"abcdab"`.

### Walkthrough

```text
s = "abcacbd"
n = 7, loop runs for i = 0 .. 3

i = 0   s[0] = a, s[6] = d   different
i = 1   s[1] = b, s[5] = b   same → return 1
```

```text
s = "abcdab"
n = 6, loop runs for i = 0 .. 2    ((6 - 1) / 2 = 2)

i = 0   a vs b   different
i = 1   b vs a   different
i = 2   c vs d   different

no match → return -1
```

### State

```text
i : current left index
n - 1 - i : its mirror index
```

### Transitions

```text
for i = 0 .. (n - 1) / 2
    if s[i] == s[n - 1 - i] → return i
return -1
```

---

## Java

```java
class Solution {
    public int firstMatchingIndex(String s) {

        int n = s.length();

        // Left half only. For odd n the last i is the middle index.
        for (int i = 0; i <= (n - 1) / 2; i++) {

            if (s.charAt(i) == s.charAt(n - 1 - i)) {
                return i;
            }
        }

        return -1;
    }
}
```

---

## C++

```cpp
class Solution {
public:

    int firstMatchingIndex(string s) {

        int n = s.size();

        // Left half only. For odd n the last i is the middle index.
        for (int i = 0; i <= (n - 1) / 2; i++) {

            if (s[i] == s[n - 1 - i]) {
                return i;
            }
        }

        return -1;
    }
};
```

---

# Complexity

Let `n = s.length()`.

```text
Time  : O(n)     at most about n / 2 comparisons
Space : O(1)
```

---

# Pattern Recognition

```text
Compare s[i] with s[n - 1 - i]
        ↓
The pair (i, n - 1 - i) repeats after the midpoint
        ↓
Scan the left half only, up to (n - 1) / 2
        ↓
Return the first matching i
```

### Remember this trigger:

> **Compare each index with its mirror `n - 1 - i` → loop `i` from `0` to `(n - 1) / 2`. An odd-length string always matches at its middle, so only even lengths can return `-1`.**

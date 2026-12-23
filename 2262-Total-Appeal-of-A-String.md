# LeetCode 2262 — Total Appeal of A String

## Problem

The **appeal** of a string is its number of distinct characters.

```text
appeal("abbca") = 3      distinct letters: a, b, c
```

Given a string `s`, return the sum of the appeal of **every substring** of `s`.

Example:

```text
s = "abbca"

length 1: "a" "b" "b" "c" "a"            1+1+1+1+1 = 5
length 2: "ab" "bb" "bc" "ca"            2+1+2+2   = 7
length 3: "abb" "bbc" "bca"              2+2+3     = 7
length 4: "abbc" "bbca"                  3+3       = 6
length 5: "abbca"                        3

total = 5 + 7 + 7 + 6 + 3 = 28
```

```text
s = "code"

length 1: 1+1+1+1 = 4
length 2: 2+2+2   = 6
length 3: 3+3     = 6
length 4: 4

total = 4 + 6 + 6 + 4 = 20
```

```text
1 <= s.length <= 10^5
s consists of lowercase English letters
```

There are `O(n^2)` substrings in total, so enumerating every one of them and comparing characters directly is too slow for `n = 10^5`.

---

# Approach 1 — Every Substring, A Fresh Distinct-Count Each Time (TLE)

### Core idea

Fix a starting index `i`. Extend the ending index `j` from `i` to `n - 1`, adding one character at a time into a map of counts. After each extension, `map.size()` is exactly the appeal of `s[i..j]`, since the map holds one entry per distinct letter seen so far.

```text
for each start i
    for each end j from i
        add s[j] to the map
        res += map.size()
```

This is correct and simple, but it does `O(n)` work for every one of the `O(n)` starts, and each step also pays map overhead. That is `O(n^2)` operations, which is too slow at `n = 10^5`.

### Walkthrough

```text
s = "code"

i = 0
  j=0 "c"   map {c}        size 1   res = 1
  j=1 "co"  map {c,o}      size 2   res = 3
  j=2 "cod" map {c,o,d}    size 3   res = 6
  j=3 "code" map {c,o,d,e} size 4   res = 10

i = 1
  j=1 "o"   size 1  res = 11
  j=2 "od"  size 2  res = 13
  j=3 "ode" size 3  res = 16

i = 2
  j=2 "d"   size 1  res = 17
  j=3 "de"  size 2  res = 19

i = 3
  j=3 "e"   size 1  res = 20

total = 20
```

### State

```text
mp  : distinct-letter counts for the current substring s[i..j]
res : running total of every substring's appeal
```

### Transitions

```text
for i = 0 .. n - 1
    mp = empty
    for j = i .. n - 1
        mp[s[j]]++
        res += mp.size()
return res
```

---

## Java

```java
class Solution {
    public long appealSum(String s) {

        long res = 0;
        int n = s.length();

        for (int i = 0; i < n; i++) {

            HashMap<Integer, Integer> mp = new HashMap<>();

            for (int j = i; j < n; j++) {

                int nm = s.charAt(j) - 'a';

                mp.put(nm, mp.getOrDefault(nm, 0) + 1);

                // map.size() is the appeal of s[i..j].
                res += mp.size();
            }
        }

        return res;
    }
}
```

---

## C++

```cpp
class Solution {
public:

    long long appealSum(string s) {

        long long res = 0;
        int n = s.size();

        for (int i = 0; i < n; i++) {

            unordered_map<char, int> mp;

            for (int j = i; j < n; j++) {

                mp[s[j]]++;

                // map.size() is the appeal of s[i..j].
                res += mp.size();
            }
        }

        return res;
    }
};
```

---

# Complexity — Approach 1

```text
Time  : O(n^2)     n starts, up to n ends each
Space : O(1)       the map never holds more than 26 entries
```

---

# Approach 2 — Count Each Letter's Contribution Directly ⭐

### Core idea

Instead of recomputing the distinct count for every substring, flip the question: **for a fixed occurrence of a letter, in how many substrings does that exact occurrence add `1` to the appeal?**

A substring's appeal counts each distinct letter **once**, regardless of how many times it repeats inside that substring. Credit that `1` to the **rightmost** occurrence of the letter within the substring. Then:

```text
total appeal of all substrings
  = sum over every occurrence of every letter
        (substrings in which this occurrence is the rightmost one of its letter)
```

For an occurrence of letter `curr` at index `i`, with `prev[curr]` the index of its previous occurrence (or `-1` if `curr` has not appeared yet):

```text
this occurrence is the rightmost 'curr' in s[start..end] exactly when
    start is in (prev[curr], i]        →  i - prev[curr] choices
    end   is in [i, n - 1]             →  n - i choices
```

Any substring with `start` in that range and `end >= i` contains this `curr` and no later one, so this occurrence is the one that gets credited. Multiplying the two counts gives exactly how many substrings this single occurrence contributes to:

```text
contribution of this occurrence = (i - prev[curr]) * (n - i)
```

Summing that over every character in `s`, in one left-to-right pass, gives the total appeal of every substring.

### Walkthrough

```text
s = "abac"        n = 4
prev = [-1, -1, -1, ..., -1]   (26 entries, all unset)

i = 0  'a'   prev['a'] = -1
       startPos = 0 - (-1) = 1     endPos = 4 - 0 = 4
       res += 1 * 4 = 4            prev['a'] = 0

i = 1  'b'   prev['b'] = -1
       startPos = 1 - (-1) = 2     endPos = 4 - 1 = 3
       res += 2 * 3 = 6  → res = 10     prev['b'] = 1

i = 2  'a'   prev['a'] = 0
       startPos = 2 - 0 = 2        endPos = 4 - 2 = 2
       res += 2 * 2 = 4  → res = 14     prev['a'] = 2

i = 3  'c'   prev['c'] = -1
       startPos = 3 - (-1) = 4     endPos = 4 - 3 = 1
       res += 4 * 1 = 4  → res = 18     prev['c'] = 3
```

Checked against the brute-force definition, `appealSum("abac") = 18`.

```text
s = "abbca"     n = 5

i = 0  'a'  prev -1   start 1  end 5   += 5             res = 5
i = 1  'b'  prev -1   start 2  end 4   += 8              res = 13
i = 2  'b'  prev  1   start 1  end 3   += 3              res = 16
i = 3  'c'  prev -1   start 4  end 2   += 8              res = 24
i = 4  'a'  prev  0   start 4  end 1   += 4              res = 28
```

Matches the official total of `28`.

### State

```text
prev[26] : last index where each letter appeared, -1 if never
res      : running total appeal
```

### Transitions

```text
for i = 0 .. n - 1
    curr = s[i] - 'a'
    startPos = i - prev[curr]
    endPos   = n - i
    res += startPos * endPos
    prev[curr] = i
return res
```

---

## Java

```java
class Solution {
    public long appealSum(String s) {

        int n = s.length();

        // prev[c] is the last index where letter c appeared, -1 if never.
        int[] prev = new int[26];
        Arrays.fill(prev, -1);

        long res = 0;

        for (int i = 0; i < n; i++) {

            int curr = s.charAt(i) - 'a';

            // Substrings whose start falls in this gap and whose end reaches i or
            // beyond count this occurrence as the rightmost 'curr' in the substring.
            long startPos = i - prev[curr];
            long endPos = n - i;

            res += startPos * endPos;

            prev[curr] = i;
        }

        return res;
    }
}
```

---

## C++

```cpp
class Solution {
public:

    long long appealSum(string s) {

        int n = s.size();

        // prev[c] is the last index where letter c appeared, -1 if never.
        vector<int> prev(26, -1);

        long long res = 0;

        for (int i = 0; i < n; i++) {

            int curr = s[i] - 'a';

            // Substrings whose start falls in this gap and whose end reaches i or
            // beyond count this occurrence as the rightmost 'curr' in the substring.
            long long startPos = i - prev[curr];
            long long endPos = n - i;

            res += startPos * endPos;

            prev[curr] = i;
        }

        return res;
    }
};
```

---

# Complexity — Approach 2

Let `n = s.length()`.

```text
Time  : O(n)    one pass, O(1) work per character
Space : O(1)    the 26-entry prev array
```

The pasted comments match: `O(N)` time, `O(1)` space.

### Why `long`

`n` can be `10^5`. A single occurrence's contribution `(i - prev[curr]) * (n - i)` can be close to `(10^5 / 2)^2 ≈ 2.5 * 10^9`, and the total sum across all characters is even larger — well past the range of a 32-bit `int`. `res`, `startPos`, and `endPos` all need `long` / `long long`.

---

# Comparing the Two Approaches

```text
Approach 1   recomputes the distinct count for every substring directly   O(n^2), TLE
Approach 2   credits each letter occurrence for exactly the substrings
             where it is the rightmost copy of that letter               O(n)
```

Both count the same thing. Approach 2 reorganizes the sum: instead of summing appeal *per substring*, it sums contribution *per letter occurrence*, and each occurrence's contribution has a closed form.

---

# Pattern Recognition

```text
Sum of "number of distinct things" over every substring or subarray
        ↓
Reassign credit: let each occurrence count only where it is the
representative (often the rightmost) instance of its value
        ↓
For that occurrence, count (choices for start) * (choices for end)
        ↓
Accumulate in one linear pass using the last-seen position per value
```

### Remember this trigger:

> **Sum of distinct-count (or similar "first/last occurrence" property) over all substrings → credit each occurrence as the rightmost copy of its value, and add `(gap since the previous occurrence) * (positions to the right, inclusive)` in one `O(n)` pass.**

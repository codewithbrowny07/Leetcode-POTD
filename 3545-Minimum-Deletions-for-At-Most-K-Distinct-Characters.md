# LeetCode 3545 — Minimum Deletions for At Most K Distinct Characters

## Problem

You are given a string `s` of lowercase letters and an integer `k`.

Delete some (possibly zero) characters so the result has **at most `k` distinct characters**.

Return the minimum number of deletions.

Example:

```text
s = "abc", k = 2

3 distinct characters, each with frequency 1
remove all of any one of them, e.g. every 'c'

answer = 1
```

```text
s = "aabb", k = 2

already exactly 2 distinct characters

answer = 0
```

```text
s = "yyyzz", k = 1

'y' frequency 3, 'z' frequency 2
remove every 'z'

answer = 2
```

```text
1 <= s.length <= 16
1 <= k <= 16
s consists only of lowercase English letters
```

There are at most 26 distinct letters, and `k` can reach `16`, so at most `10` letters ever need to be dropped entirely.

---

# Approach — Drop the Least Frequent Letters Entirely

### Core idea

Deleting only **some** occurrences of a letter never removes it from the distinct count; a letter is gone only once every occurrence is deleted. So the real decision is: **which whole letters to drop**, not how many of each to remove.

```text
m = number of distinct letters in s

m <= k      nothing to drop, answer = 0
m > k       drop exactly m - k letters
```

To minimize deletions, drop the letters with the **smallest** frequencies, since each dropped letter costs its entire frequency.

```text
collect the frequency of every letter that appears
take the (m - k) smallest frequencies
their sum is the answer
```

### Why a min-heap works

A `PriorityQueue` keeps the smallest frequency on top. Pulling from it while more than `k` frequencies remain removes exactly the smallest ones first, in order, which is the greedy rule above.

```text
while the heap holds more than k frequencies
    pop the smallest, add it to the answer
```

When the heap already has `k` or fewer entries, the loop never runs and the answer is `0`.

### Walkthrough

```text
s = "abc", k = 2

freq: a=1, b=1, c=1
heap: [1, 1, 1]     size 3 > k = 2

pop 1 → res = 1, heap size 2 → stop (2 is not > 2)

answer = 1
```

```text
s = "yyyzz", k = 1

freq: y=3, z=2
heap: [2, 3]        size 2 > k = 1

pop 2 → res = 2, heap size 1 → stop

answer = 2
```

### State

```text
freq[26] : count of each letter
pq       : min-heap of the positive frequencies
res      : total characters removed so far
```

### Transitions

```text
count freq[c] for each character
push every freq[c] > 0 into pq
while pq.size() > k
    res += pq.poll()
return res
```

---

## Java

```java
class Solution {
    public int minDeletion(String s, int k) {

        int n = s.length();
        int[] freq = new int[26];

        for (int i = 0; i < n; i++) {
            freq[s.charAt(i) - 'a']++;
        }

        PriorityQueue<Integer> pq = new PriorityQueue<>();

        for (int fq : freq) {
            if (fq > 0) {
                pq.offer(fq);
            }
        }

        int res = 0;

        // Drop the smallest frequencies first until at most k distinct letters remain.
        while (pq.size() > k) {
            res += pq.poll();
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

    int minDeletion(string s, int k) {

        int freq[26] = {0};

        for (char c : s) {
            freq[c - 'a']++;
        }

        priority_queue<int, vector<int>, greater<int>> pq;

        for (int fq : freq) {
            if (fq > 0) {
                pq.push(fq);
            }
        }

        int res = 0;

        // Drop the smallest frequencies first until at most k distinct letters remain.
        while ((int)pq.size() > k) {
            res += pq.top();
            pq.pop();
        }

        return res;
    }
};
```

---

# Complexity — Heap Version

At most `26` distinct letters ever exist.

```text
Time  : O(n + 26 log 26)  ~  O(n)    counting is linear, the heap work is a constant
Space : O(26)             ~  O(1)    the frequency array and the heap
```

The pasted comment writes this as `O(N)` time and `O(N)` space. The heap itself never holds more than `26` entries regardless of `s.length()`, so the tight space bound is `O(1)`. With `n <= 16` here, every bound is tiny either way.

---

# Approach 2 — Sort the Frequencies Instead of a Heap

### Core idea

A heap is one way to repeatedly find the current smallest value. Since all `26` frequencies are known up front, sorting them once does the same job without the repeated pop/compare overhead of a heap:

```text
sort the frequency array ascending
m = number of positive frequencies  (equivalently, drop the leading zeros)
drop = max(0, m - k)
answer = sum of the drop smallest positive frequencies
```

Sorting the whole 26-length array (including the zero entries for missing letters) and then summing its first `26 - k` entries gives the same result directly, since the zero entries sit at the front and contribute nothing:

```text
sort freq[0..25] ascending
answer = sum(freq[0 .. 26 - k - 1])      (guaranteed in range since k <= 16 < 26)
```

### Walkthrough

```text
s = "abc", k = 2

freq (26 letters) sorted: 0,0,...,0 (23 zeros), 1, 1, 1
sum of the first 26 - 2 = 24 entries = 23 zeros + the smallest 1 = 1

answer = 1
```

### State

```text
freq[26] : sorted frequency of every letter, 0 for letters absent from s
```

### Transitions

```text
count freq[c] for each character
sort freq ascending
answer = sum of freq[0 .. 26 - k - 1]
```

---

## Java

```java
class Solution {
    public int minDeletion(String s, int k) {

        int[] freq = new int[26];

        for (char c : s.toCharArray()) {
            freq[c - 'a']++;
        }

        Arrays.sort(freq);

        int res = 0;

        // The zero entries for missing letters sit at the front and add nothing.
        for (int i = 0; i < 26 - k; i++) {
            res += freq[i];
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

    int minDeletion(string s, int k) {

        vector<int> freq(26, 0);

        for (char c : s) {
            freq[c - 'a']++;
        }

        sort(freq.begin(), freq.end());

        // accumulate over the smallest 26 - k entries.
        return accumulate(freq.begin(), freq.end() - k, 0);
    }
};
```

---

# Complexity — Sort Version

```text
Time  : O(n + 26 log 26)  ~  O(n)
Space : O(26)             ~  O(1)
```

Same bounds as the heap version. This one avoids maintaining a heap structure, trading it for a single sort of a fixed 26-element array.

---

# Pattern Recognition

```text
Removing a category entirely costs its whole frequency, partial removal buys nothing
        ↓
Count frequencies of every category
        ↓
Keep the k largest, drop the rest
        ↓
Drop the smallest frequencies first to minimize total cost
        ↓
A min-heap or a single sort both pick out the smallest values directly
```

### Remember this trigger:

> **Keep at most `k` distinct categories, paying the full frequency to remove one → count frequencies, then discard the smallest ones until only `k` remain. A min-heap or a sort of the (at most 26) counts both do this in effectively `O(n)`.**

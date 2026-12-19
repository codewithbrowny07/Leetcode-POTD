# LeetCode 1961 — Check If String Is a Prefix of Array

## Problem

You are given a string `s` and an array of strings `words`.

A string `s` is a **prefix** of the array when it can be built by concatenating the first `k` words in order, for some `1 <= k <= words.length`.

Return `true` if `s` is a prefix of `words`, otherwise `false`.

Example:

```text
s = "iloveleetcode"
words = ["i", "love", "leetcode", "apples"]

"i" + "love" + "leetcode" = "iloveleetcode"

answer = true
```

```text
s = "iloveleetcode"
words = ["apples", "i", "love", "leetcode"]

the first word is "apples", which does not match the start of s

answer = false
```

```text
s = "a"
words = ["aa"]

"aa" is longer than s, so no prefix can equal s

answer = false
```

```text
1 <= words.length <= 100
1 <= words[i].length <= 20
1 <= s.length <= 1000
s and words[i] consist of lowercase English letters
```

---

# Approach 1 — Build the Prefix, Compare Each Time

### Core idea

Concatenate the words one at a time into a builder. After each word, compare the builder with `s`:

```text
builder equals s          → true
builder longer than s     → false, it can never shrink back
otherwise                 → add the next word
```

The length check is what makes the early exit safe. Every word has at least one letter, so the builder only grows. Once it passes `s.length()`, it can never equal `s` again.

### Walkthrough

```text
s = "iloveleetcode", words = ["i", "love", "leetcode", "apples"]

"i"            length 1,  not equal, not longer
"ilove"        length 5,  not equal, not longer
"iloveleetcode" length 13, equal → true
```

```text
s = "a", words = ["aa"]

"aa"           length 2 > 1  → false
```

### The final `return` is always false

The loop already compares the builder with `s` after each word. If the last word matched, the loop would have returned `true`. Reaching the final line means no earlier word matched, so the last comparison is false too. The final line can be written as `return false`.

### Cost

Each comparison converts the builder to a string and copies it. The builder can be as long as `s`, so the work per word is `O(s.length())`. With `k` words used, the total is `O(k · L)`, where `L = s.length()`. At the limits that is about `100 · 1000 = 10^5`, which is fine.

### State

```text
strb : concatenation of the first i words
```

### Transitions

```text
for each word
    append it to strb
    if strb equals s     → true
    if strb is longer than s → false
return false
```

---

## Java — Approach 1

```java
class Solution {
    public boolean isPrefixString(String s, String[] words) {

        int n = words.length;
        StringBuilder strb = new StringBuilder();

        for (int i = 0; i < n; i++) {

            strb.append(words[i]);

            if (strb.toString().equals(s)) {
                return true;
            }

            // Words are non-empty, so the prefix only grows. Once it is longer than s, stop.
            if (strb.length() > s.length()) {
                return false;
            }
        }

        // Every match would have returned already.
        return false;
    }
}
```

---

## C++ — Approach 1

```cpp
class Solution {
public:

    bool isPrefixString(string s, vector<string>& words) {

        string built;

        for (const string& word : words) {

            built += word;

            if (built == s) {
                return true;
            }

            // Words are non-empty, so the prefix only grows. Once it is longer than s, stop.
            if (built.size() > s.size()) {
                return false;
            }
        }

        // Every match would have returned already.
        return false;
    }
};
```

---

# Approach 2 — Walk Through `s` Without Building ⭐

### Core idea

Skip the builder entirely. Keep a position `pos` in `s` that marks how much of `s` the words have matched so far:

```text
word must match s starting at pos
    s.startsWith(word, pos)  → matches, move pos forward by word length
    otherwise                → false
pos == s.length()            → true
```

Each word is checked against `s` directly, so nothing is copied.

### Walkthrough

```text
s = "iloveleetcode", words = ["i", "love", "leetcode", "apples"]

pos = 0    "i"          matches at 0  → pos = 1
pos = 1    "love"       matches at 1  → pos = 5
pos = 5    "leetcode"   matches at 5  → pos = 13 = s.length() → true
```

```text
s = "iloveleetcode", words = ["apples", ...]

pos = 0    "apples" does not match at 0 → false
```

### Length guard

The check `pos + word.length() > s.length()` is not needed for correctness, because `startsWith` already fails when the word runs past the end. It only avoids an unnecessary call.

### State

```text
pos : number of characters of s matched so far
```

### Transitions

```text
for each word
    if s does not start with word at pos → return false
    pos += word.length()
    if pos == s.length()                  → return true
return false
```

---

## Java — Approach 2

```java
class Solution {
    public boolean isPrefixString(String s, String[] words) {

        int pos = 0;

        for (String word : words) {

            // The word must match s starting exactly at pos.
            if (!s.startsWith(word, pos)) {
                return false;
            }

            pos += word.length();

            // s is fully matched by the words used so far.
            if (pos == s.length()) {
                return true;
            }
        }

        return false;
    }
}
```

---

## C++ — Approach 2

```cpp
class Solution {
public:

    bool isPrefixString(string s, vector<string>& words) {

        size_t pos = 0;

        for (const string& word : words) {

            // The word must match s starting exactly at pos.
            if (s.compare(pos, word.size(), word) != 0) {
                return false;
            }

            pos += word.size();

            // s is fully matched by the words used so far.
            if (pos == s.size()) {
                return true;
            }
        }

        return false;
    }
};
```

`s.compare(pos, len, word)` compares `s.substr(pos, len)` with `word`. If the substring is shorter than `word` because `s` ended, the two differ in length, so the result is non-zero and the function returns `false`.

---

# Complexity

Let `L = s.length()`, `k` = number of words used (`k <= words.length <= 100`).

```text
Approach 1
    Time  : O(k · L)      each step copies the builder, up to L characters
    Space : O(L)          the builder

Approach 2
    Time  : O(L)          every character of s is matched at most once
    Space : O(1)          only the position pos
```

The pasted comments say `O(N)` for both time and space. That holds if `N` means the total length of the matched prefix. With the builder copy each iteration, the time is `O(k · L)`, which is still small at the limits.

---

# Pattern Recognition

```text
Check whether concatenating a prefix of an array equals a target
        ↓
Either rebuild the concatenation and compare, or
        ↓
Walk the target with a position and match each piece in place
        ↓
Stop early when a piece fails, or when the target is fully covered
```

### Remember this trigger:

> **Does a prefix of this list of strings concatenate to `s`? → walk `s` with a position and match each word in place using `startsWith`. Return `true` when the position reaches the end of `s`, `false` on the first mismatch.**

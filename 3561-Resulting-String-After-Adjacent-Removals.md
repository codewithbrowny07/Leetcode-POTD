# LeetCode 3561 — Resulting String After Adjacent Removals

## Problem

You are given a string `s` of lowercase English letters.

While the string has two adjacent characters that are **consecutive in the alphabet**, remove the **leftmost** such pair, in either order (`"ab"` or `"ba"`). The remaining characters close the gap.

The alphabet is **circular**, so `'a'` and `'z'` are consecutive.

Return the string left when no more removals are possible.

Example:

```text
s = "abc"

remove "ab"  → "c"

answer = "c"
```

```text
s = "adcb"

remove "dc"  → "ab"
remove "ab"  → ""

answer = ""
```

```text
s = "zadb"

remove "za"  → "db"      ('z' and 'a' are consecutive)

answer = "db"
```

```text
1 <= s.length <= 10^5
s consists only of lowercase English letters
```

Two letters are consecutive when their codes differ by `1` or by `25`:

```text
'b' - 'a' = 1       consecutive
'z' - 'a' = 25      consecutive through the wrap-around
```

---

# Approach 1 — Stack of Letter Codes

### Core idea

Removals cascade, as with matching brackets: deleting a pair can bring two new neighbors together. A stack models that.

The stack holds the part of the prefix that has not been cancelled. Read characters left to right:

```text
the new character is consecutive with the top    pop the top (the pair disappears)
otherwise                                        push the new character
```

After the last character, the stack holds the answer from bottom to top.

### The a/z wrap-around

The distance between two letter codes `x` and `y` is `|x - y|`. Consecutive means `1` or `25`.

The pasted stack version tests only `== 1`. That misses `'a'`/`'z'`:

```text
s = "zadb"
z → push
a → |25 - 0| = 25, not 1 → push        wrong: "za" should disappear
```

It would return `"zadb"` instead of `"db"`. Testing `diff == 1 || diff == 25` fixes it, and the code below includes that fix.

### Walkthrough

```text
s = "adcb"

a        stack [a]
d        |3 - 0| = 3        push       [a, d]
c        |2 - 3| = 1        pop        [a]
b        |1 - 0| = 1        pop        []

answer = ""
```

```text
s = "zadb"

z        stack [z]
a        |0 - 25| = 25      pop        []
d        stack [d]
b        |1 - 3| = 2        push       [d, b]

answer = "db"
```

### State

```text
stk  : letter codes (0 for 'a' ... 25 for 'z') that survive so far
curr : code of the character being read
```

### Transitions

```text
diff = |stk.peek() - curr|
if the stack is non-empty and (diff == 1 or diff == 25)
    pop
else
    push curr
at the end, read the stack bottom to top
```

---

## Java

```java
class Solution {
    public String resultingString(String s) {

        int n = s.length();

        StringBuilder strb = new StringBuilder();
        Stack<Integer> stk = new Stack<>();

        for (int i = 0; i < n; i++) {

            int curr = s.charAt(i) - 'a';

            // Consecutive letters differ by 1, or by 25 for the pair 'a' and 'z'.
            if (!stk.isEmpty()) {
                int diff = Math.abs(stk.peek() - curr);

                if (diff == 1 || diff == 25) {
                    stk.pop();
                    continue;
                }
            }

            stk.push(curr);
        }

        // Pop gives top to bottom, so reverse at the end.
        while (!stk.isEmpty()) {
            strb.append((char) (stk.pop() + 'a'));
        }

        return strb.reverse().toString();
    }
}
```

---

## C++

```cpp
class Solution {
public:

    string resultingString(string s) {

        int n = s.size();

        stack<int> stk;

        for (int i = 0; i < n; i++) {

            int curr = s[i] - 'a';

            // Consecutive letters differ by 1, or by 25 for the pair 'a' and 'z'.
            if (!stk.empty()) {
                int diff = abs(stk.top() - curr);

                if (diff == 1 || diff == 25) {
                    stk.pop();
                    continue;
                }
            }

            stk.push(curr);
        }

        // Pop gives top to bottom, so reverse at the end.
        string result;

        while (!stk.empty()) {
            result += (char)(stk.top() + 'a');
            stk.pop();
        }

        reverse(result.begin(), result.end());

        return result;
    }
};
```

---

# Complexity — Approach 1

Let `n = s.length()`.

```text
Time  : O(n)    each character is pushed once and popped at most once
Space : O(n)    the stack, plus the output string
```

---

# Approach 2 — The StringBuilder Is the Stack ⭐

### Core idea

The answer string is built left to right, and only its last character is ever compared or removed. That makes the output itself the stack:

```text
last character of the builder  =  top of the stack
append                         =  push
deleteCharAt(last)             =  pop
```

No separate stack, no reversal at the end.

For each character `curr`:

```text
diff = |curr - last|
diff == 1 or diff == 25   →  delete the last character, skip curr
otherwise                 →  append curr
```

The difference is taken on the characters directly. `'a'` is 97 and `'z'` is 122, so the pair gives `25`.

### Walkthrough

```text
s = "adcb"

a        builder "a"
d        diff = 3         append      "ad"
c        diff = 1         delete      "a"
b        diff = 1         delete      ""

answer = ""
```

```text
s = "zadb"

z        builder "z"
a        diff = 25        delete      ""
d        builder "d"
b        diff = 2         append      "db"

answer = "db"
```

### State

```text
strb : the surviving characters so far, last character is the stack top
```

### Transitions

```text
if strb is non-empty
    last = strb's last character
    diff = |curr - last|
    if diff == 1 or diff == 25
        remove the last character, continue
append curr
```

---

## Java

```java
class Solution {
    public String resultingString(String s) {

        int n = s.length();
        StringBuilder strb = new StringBuilder();

        for (int i = 0; i < n; i++) {

            char curr = s.charAt(i);

            if (strb.length() > 0) {

                char last = strb.charAt(strb.length() - 1);
                int diff = Math.abs(curr - last);

                // 1 → neighbors in the alphabet, 25 → the circular pair 'a' and 'z'.
                if (diff == 1 || diff == 25) {
                    strb.deleteCharAt(strb.length() - 1);
                    continue;
                }
            }

            strb.append(curr);
        }

        return strb.toString();
    }
}
```

---

## C++

```cpp
class Solution {
public:

    string resultingString(string s) {

        int n = s.size();
        string result;

        for (int i = 0; i < n; i++) {

            char curr = s[i];

            if (!result.empty()) {

                char last = result.back();
                int diff = abs(curr - last);

                // 1 → neighbors in the alphabet, 25 → the circular pair 'a' and 'z'.
                if (diff == 1 || diff == 25) {
                    result.pop_back();
                    continue;
                }
            }

            result.push_back(curr);
        }

        return result;
    }
};
```

---

# Complexity — Approach 2

```text
Time  : O(n)    deleteCharAt on the last index and append are O(1)
Space : O(n)    the builder holds at most n characters
```

---

# Comparing the Two

```text
Approach 1   separate stack of codes, reversed at the end, needs the 25 check added
Approach 2   output builder doubles as the stack, no reversal, same O(n) time and space
```

Both are linear. The second removes the extra container and the final reverse.

---

# Pattern Recognition

```text
Remove adjacent pairs repeatedly, and removals can cascade
        ↓
Stack: keep the part that survives, compare each new item with the top
        ↓
Circular alphabet → consecutive means a difference of 1 or 25
        ↓
The output itself can act as the stack
```

### Remember this trigger:

> **Repeated removal of adjacent pairs that can chain → one pass with a stack, pop when the new letter is consecutive with the top. On a circular alphabet the difference is `1` or `25`.**

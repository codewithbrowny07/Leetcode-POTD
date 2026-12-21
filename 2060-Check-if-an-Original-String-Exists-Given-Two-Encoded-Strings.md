# LeetCode 2060 — Check if an Original String Exists Given Two Encoded Strings

## Problem

An **original** string of lowercase letters can be **encoded**:

1. Split it into some non-empty pieces.
2. Replace some of those pieces (any number, maybe none) with their **length**, written as a decimal number.
3. Concatenate the pieces.

```text
"abcdefghijklmnop"
split      ["ab", "cdefghijklmn", "o", "p"]
replace    ["ab", "12",            "1", "p"]
encoded    "ab121p"
```

Given two encoded strings `s1` and `s2`, return `true` if some original string could produce **both** of them.

Example:

```text
s1 = "internationalization"
s2 = "i18n"

s1 itself can be the original, unsplit.
s2 splits the same original as "i" + "nternationalizatio" + "n", replacing the middle
piece (length 18) with "18".

answer = true
```

```text
s1 = "l123e"
s2 = "44"

original = "leetcode"
s1: "l" + "e"(1) + "et"(2) + "cod"(3) + "e"       → "l123e"
s2: "leet"(4) + "code"(4)                         → "44"

answer = true
```

```text
s1 = "a5b"
s2 = "c5b"

the original must start with 'a' (from s1) and with 'c' (from s2) at the same time

answer = false
```

```text
1 <= s1.length, s2.length <= 40
s1 and s2 consist of digits 1-9 and lowercase English letters
consecutive digits in s1 and s2 never exceed length 3
```

A digit run never contains `0`, and runs of up to 3 digits mean the encoded length of any single replaced piece is at most `999`.

---

# Approach 1 — Expand Every Wildcard Pattern (TLE)

### Core idea

Turn each encoded string into every possible **pattern** it could have come from: letters stay letters, and every digit run is replaced by that many `'#'` wildcard characters, standing for "any `k` letters, not yet known."

A digit run does not have to be read as one number. `"123"` could be the number `123`, or `"1"` followed by `"23"`, or `"12"` followed by `"3"`, or `"1"`, `"2"`, `"3"` one at a time. `generate` tries every prefix length (`1`, `2`, or `3` digits) as the next number, appends that many `'#'`, and recurses on the rest.

Two patterns (one from each string) are **compatible** when they have the same length and, at every position, the characters agree whenever neither side is `'#'`.

```text
generate every pattern of s1 into "first"
generate every pattern of s2 into "second"
return true if any pattern in first is compatible with any pattern in second
```

### Walkthrough

```text
s1 = "a5b"

patterns: "a#####b"   (digit run "5" read as the single number 5)

s2 = "c5b"

patterns: "c#####b"

compatible("a#####b", "c#####b")?
  index 0: 'a' vs 'c', neither is '#', and they differ   → not compatible

no compatible pair → false
```

```text
s1 = "l123e"

one reading of "123": the whole run as 123     → "l" + 123 '#' + "e"
another reading: "1" then "23"                 → "l" + 1 '#' + 23 '#' + "e"
another reading: "12" then "3"                 → "l" + 12 '#' + 3 '#' + "e"
another reading: "1", "2", "3" one at a time    → "l" + 1 + 1 + 1 '#' + "e"

s2 = "44"

one reading of each "4": 4 '#' + 4 '#'          → "########"  (length 8)

compatible when some pattern from s1 has length 8 with "l" at index 0 and "e" at the
last index: "l" + 6 '#' + "e" has length 8 and matches that shape      → true
```

### State

```text
current : the pattern built so far ('#' blocks for replaced pieces, letters otherwise)
results : every distinct pattern reachable from the given string
```

### Transitions

```text
generate(s, index, current, results):
    index == s.length()        save current, return
    s[index] is a letter       append it, recurse, remove it
    s[index] is a digit        for each run length 1, 2, 3 (while still digits):
                                    number = value of that many digits
                                    append number '#' characters
                                    recurse from the character after the run
                                    remove those '#' characters

compatible(a, b):
    same length, and every position agrees unless either side is '#'
```

---

## Java

```java
class Solution {

    public boolean possiblyEquals(String s1, String s2) {

        Set<String> first = new HashSet<>();
        Set<String> second = new HashSet<>();

        generate(s1, 0, new StringBuilder(), first);
        generate(s2, 0, new StringBuilder(), second);

        for (String a : first) {
            for (String b : second) {
                if (compatible(a, b)) {
                    return true;
                }
            }
        }

        return false;
    }

    private void generate(String s, int index, StringBuilder current, Set<String> results) {

        if (index == s.length()) {
            results.add(current.toString());
            return;
        }

        char ch = s.charAt(index);

        if (Character.isLetter(ch)) {
            current.append(ch);
            generate(s, index + 1, current, results);
            current.deleteCharAt(current.length() - 1);
            return;
        }

        int number = 0;

        // Try reading the digit run as a 1-digit, 2-digit, or 3-digit number.
        for (int end = index; end < s.length() && end < index + 3
                && Character.isDigit(s.charAt(end)); end++) {

            number = number * 10 + (s.charAt(end) - '0');

            for (int k = 0; k < number; k++) {
                current.append('#');
            }

            generate(s, end + 1, current, results);

            current.setLength(current.length() - number);
        }
    }

    private boolean compatible(String a, String b) {

        if (a.length() != b.length()) {
            return false;
        }

        for (int i = 0; i < a.length(); i++) {

            if (a.charAt(i) != '#' && b.charAt(i) != '#' && a.charAt(i) != b.charAt(i)) {
                return false;
            }
        }

        return true;
    }
}
```

---

## C++

```cpp
class Solution {
public:

    bool possiblyEquals(string s1, string s2) {

        unordered_set<string> first;
        unordered_set<string> second;

        string current;
        generate(s1, 0, current, first);
        current.clear();
        generate(s2, 0, current, second);

        for (const string& a : first) {
            for (const string& b : second) {
                if (compatible(a, b)) {
                    return true;
                }
            }
        }

        return false;
    }

private:

    void generate(const string& s, int index, string& current, unordered_set<string>& results) {

        if (index == (int)s.size()) {
            results.insert(current);
            return;
        }

        char ch = s[index];

        if (isalpha(ch)) {
            current.push_back(ch);
            generate(s, index + 1, current, results);
            current.pop_back();
            return;
        }

        int number = 0;

        // Try reading the digit run as a 1-digit, 2-digit, or 3-digit number.
        for (int end = index; end < (int)s.size() && end < index + 3
                && isdigit(s[end]); end++) {

            number = number * 10 + (s[end] - '0');

            current.append(number, '#');

            generate(s, end + 1, current, results);

            current.resize(current.size() - number);
        }
    }

    bool compatible(const string& a, const string& b) {

        if (a.size() != b.size()) {
            return false;
        }

        for (int i = 0; i < (int)a.size(); i++) {
            if (a[i] != '#' && b[i] != '#' && a[i] != b[i]) {
                return false;
            }
        }

        return true;
    }
};
```

---

# Complexity — Approach 1

```text
Time  : exponential in the number of digit runs
Space : exponential, every generated pattern is stored
```

Each digit run of up to 3 digits can be read in several ways, and each reading recurses into the rest of the string with the remaining digits re-examined the same way. The number of distinct patterns multiplies across runs, and `s1`, `s2` can each hold several runs within 40 characters, so the two sets can grow very large before the nested comparison even starts. That is why this version times out.

---

# Approach 2 — Memoized DFS on `(i, j, diff)` ⭐

### Core idea

Never materialize a pattern. Walk `s1` from index `i` and `s2` from index `j` at the same time, and track **how far ahead** one side is because of a digit block whose exact split is not yet decided:

```text
diff > 0   s1 has consumed diff more original characters than s2 has matched yet
diff < 0   s2 is the one ahead by |diff|
diff == 0  both sides are matched up to the same point in the original string
```

At each state `(i, j, diff)`, four kinds of moves are possible:

```text
read a digit run in s1       pick a prefix of it as a number, add that number to diff
read a digit run in s2       pick a prefix of it as a number, subtract it from diff
diff > 0 and s2 has a letter  that letter is absorbed by the unresolved part of s1, diff - 1
diff < 0 and s1 has a letter  symmetric: s1's letter is absorbed, diff + 1
diff == 0 and both have letters  they must be the same letter, advance both by 1
```

Success is reaching `i == n`, `j == m`, `diff == 0`: both strings are fully consumed and nothing is left owed either way.

### Why the digit branch tries every prefix length

The same ambiguity from Approach 1 remains: a run of `k` digits (`k <= 3`) can be read as a 1-, 2-, or 3-digit number before the rest of the run is parsed separately. The loop tries each length and recurses with that block's length folded into `diff`.

### Why letters are absorbed one at a time

When `diff > 0`, `s1` has already "promised" `diff` original characters that `s2` has not matched yet. A letter in `s2` can only stand for **one** original character, so it reduces the IOU by exactly `1`. This is also why the digit side's number is added or subtracted all at once (a replaced piece of length `k` is k original characters, known together), while the letter side can only close the gap one character at a time.

### Walkthrough

```text
s1 = "l123e"      n = 5
s2 = "44"         m = 2

func(0, 0, 0)
  s1[0] = 'l' is a letter, s2[0] = '4' is a digit, diff == 0 so the letter-match
  branch needs digits on both sides to be absent; here only the digit branch for
  s2 applies (and the letter branch for s1 is tried through later states)

  from s2's digit run "44" at j = 0: reading the first "4" → number 4, diff -= 4 → -4
  func(0, 1, -4)

  diff < 0 and s1[0] = 'l' is a letter → absorb it, diff + 1 = -3
  func(1, 1, -3)   (one letter of s1 "spent" against s2's pending 4)

  ... after 4 letters of s1 ("l","1"? no -- s1 has digits here too, so s1's own
  digit run "123" is read similarly, each unit folding into diff ...)

  eventually both runs are fully consumed with diff back to 0 and i = n, j = m
  → true
```

The important shape to remember, without tracing every branch: whichever side is reading a number commits to that many original characters at once, and the other side either matches letters one at a time or reads its own number, until the ledger `diff` returns to `0` exactly when both strings run out.

```text
s1 = "a5b"
s2 = "c5b"

func(0, 0, 0): both s1[0] and s2[0] are letters, diff == 0, so the letter-match
branch applies: compare 'a' with 'c' directly → mismatch, no other branch applies
at i = 0, j = 0, diff = 0 (neither side has a digit here)

ans = false, memoized at (0, 0, offset)
```

### State

```text
i, j   : how much of s1 and s2 has been scanned
diff   : original characters s1 has committed to beyond what s2 has matched
         (negative means s2 is ahead instead)
dp[i][j][diff + offset] : memoized answer, offset keeps the index non-negative
```

### Transitions

```text
func(i, j, diff):
    i == n and j == m          → diff == 0

    memoized? return it

    if s1[i] is a digit        try each 1..3 digit prefix as number, recurse with diff + number
    if s2[j] is a digit        try each 1..3 digit prefix as number, recurse with diff - number
    if diff > 0 and s2[j] is a letter   recurse(i, j + 1, diff - 1)
    if diff < 0 and s1[i] is a letter   recurse(i + 1, j, diff + 1)
    if diff == 0 and both are matching letters   recurse(i + 1, j + 1, 0)

    memoize and return the first branch that succeeds
```

---

## Java

```java
class Solution {

    private Boolean[][][] dp;
    private String s1, s2;
    private int n, m;

    public boolean possiblyEquals(String s1, String s2) {

        this.s1 = s1;
        this.s2 = s2;

        n = s1.length();
        m = s2.length();

        // diff ranges from -1000 to 1000, offset by 1000 to index the array.
        dp = new Boolean[n + 1][m + 1][2001];

        return func(0, 0, 0);
    }

    private boolean func(int i, int j, int diff) {

        if (i == n && j == m) {
            return diff == 0;
        }

        int offset = 1000;

        if (dp[i][j][diff + offset] != null) {
            return dp[i][j][diff + offset];
        }

        boolean ans = false;

        // Parse digits from s1: every prefix length of the run is a candidate number.
        if (i < n && Character.isDigit(s1.charAt(i))) {
            int num = 0;

            for (int k = i; k < n && k < i + 3 && Character.isDigit(s1.charAt(k)); k++) {

                num = num * 10 + s1.charAt(k) - '0';

                if (func(k + 1, j, diff + num)) {
                    ans = true;
                    break;
                }
            }
        }

        // Parse digits from s2, same idea, subtracting from diff.
        if (!ans && j < m && Character.isDigit(s2.charAt(j))) {
            int num = 0;

            for (int k = j; k < m && k < j + 3 && Character.isDigit(s2.charAt(k)); k++) {

                num = num * 10 + s2.charAt(k) - '0';

                if (func(i, k + 1, diff - num)) {
                    ans = true;
                    break;
                }
            }
        }

        // s1 has extra pending length: a letter in s2 closes the gap by one.
        if (!ans && diff > 0 && j < m && Character.isLetter(s2.charAt(j))) {
            ans = func(i, j + 1, diff - 1);
        }

        // s2 has extra pending length: a letter in s1 closes the gap by one.
        if (!ans && diff < 0 && i < n && Character.isLetter(s1.charAt(i))) {
            ans = func(i + 1, j, diff + 1);
        }

        // Both sides aligned: the letters must match exactly.
        if (!ans && diff == 0 && i < n && j < m
                && Character.isLetter(s1.charAt(i))
                && Character.isLetter(s2.charAt(j))) {

            if (s1.charAt(i) == s2.charAt(j)) {
                ans = func(i + 1, j + 1, 0);
            }
        }

        dp[i][j][diff + offset] = ans;
        return ans;
    }
}
```

---

## C++

```cpp
class Solution {
public:

    bool possiblyEquals(string s1, string s2) {

        this->s1 = s1;
        this->s2 = s2;

        n = s1.size();
        m = s2.size();

        // -1 = not visited, 0 = false, 1 = true. diff ranges -1000..1000, offset by 1000.
        dp.assign(n + 1, vector<vector<int8_t>>(m + 1, vector<int8_t>(2001, -1)));

        return func(0, 0, 0);
    }

private:

    string s1, s2;
    int n, m;
    vector<vector<vector<int8_t>>> dp;
    static const int OFFSET = 1000;

    bool func(int i, int j, int diff) {

        if (i == n && j == m) {
            return diff == 0;
        }

        if (dp[i][j][diff + OFFSET] != -1) {
            return dp[i][j][diff + OFFSET];
        }

        bool ans = false;

        // Parse digits from s1: every prefix length of the run is a candidate number.
        if (!ans && i < n && isdigit(s1[i])) {
            int num = 0;

            for (int k = i; k < n && k < i + 3 && isdigit(s1[k]); k++) {

                num = num * 10 + (s1[k] - '0');

                if (func(k + 1, j, diff + num)) {
                    ans = true;
                    break;
                }
            }
        }

        // Parse digits from s2, same idea, subtracting from diff.
        if (!ans && j < m && isdigit(s2[j])) {
            int num = 0;

            for (int k = j; k < m && k < j + 3 && isdigit(s2[k]); k++) {

                num = num * 10 + (s2[k] - '0');

                if (func(i, k + 1, diff - num)) {
                    ans = true;
                    break;
                }
            }
        }

        // s1 has extra pending length: a letter in s2 closes the gap by one.
        if (!ans && diff > 0 && j < m && isalpha(s2[j])) {
            ans = func(i, j + 1, diff - 1);
        }

        // s2 has extra pending length: a letter in s1 closes the gap by one.
        if (!ans && diff < 0 && i < n && isalpha(s1[i])) {
            ans = func(i + 1, j, diff + 1);
        }

        // Both sides aligned: the letters must match exactly.
        if (!ans && diff == 0 && i < n && j < m
                && isalpha(s1[i]) && isalpha(s2[j])) {

            if (s1[i] == s2[j]) {
                ans = func(i + 1, j + 1, 0);
            }
        }

        dp[i][j][diff + OFFSET] = ans ? 1 : 0;
        return ans;
    }
};
```

---

# Complexity — Approach 2

```text
Time  : O(n * m * 2001)
Space : O(n * m * 2001 + n + m)
```

The three dimensions bound the number of distinct states; each state does `O(1)` work beyond the small, constant-bounded loops over a digit run (at most 3 iterations). The `+ n + m` term is the recursion depth of the DFS call stack.

`2001` comes from `diff` ranging over `-1000 .. 1000`. With encoded strings at most 40 characters and digit runs at most 3 digits (so a single replaced piece is at most `999` original characters), the running imbalance between the two sides never needs to go outside that window.

---

# Comparing the Two Approaches

```text
Approach 1   materializes every possible decoding as a pattern string, then compares
             pairs of patterns              → exponential blowup, TLE

Approach 2   never materializes a decoding; tracks only the current length gap
             between the two readings as one integer, memoized per (i, j, diff)
             → polynomial, passes
```

Both encode the same idea — a digit run can split into several real lengths, and letters must align exactly once the gap closes. Approach 2 compresses "which letters have been produced" into a single running difference instead of an explicit string, which is what keeps the state space small.

---

# Pattern Recognition

```text
Two encodings of an unknown string, digits stand for unknown-length wildcard runs
        ↓
Materializing every decoding explodes combinatorially
        ↓
Track two scan positions plus one signed "length owed" instead of actual characters
        ↓
Digits commit a whole block to the ledger at once; letters close it one unit at a time
        ↓
Memoize on (i, j, diff); success needs both strings finished and diff back to 0
```

### Remember this trigger:

> **Two strings that encode the same unknown original, with digit runs as variable-length wildcards → DFS on `(i, j, diff)` where `diff` is the pending length gap between the two sides. Digits add or subtract the whole block; letters close the gap one character at a time; memoize because `diff` is bounded by the largest possible encoded length.**

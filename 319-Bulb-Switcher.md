# LeetCode 319 — Bulb Switcher

## Problem

There are `n` bulbs, numbered `1` to `n`, all initially **off**.

Perform `n` rounds:

```text
round i (1 <= i <= n): toggle every bulb whose number is a multiple of i
```

After all `n` rounds, return how many bulbs are **on**.

Example:

```text
n = 3

round 1: toggle 1, 2, 3   →  on, on, on
round 2: toggle 2         →  on, off, on
round 3: toggle 3         →  on, off, off

answer = 1
```

```text
n = 0

answer = 0
```

```text
n = 1

round 1: toggle 1   →  on

answer = 1
```

```text
0 <= n <= 10^9
```

---

# Approach — Count the Perfect Squares

### Core idea

Bulb `k` is toggled once in round `i` for every `i` that **divides** `k`. So bulb `k` gets toggled exactly `d(k)` times, where `d(k)` is the number of divisors of `k`.

```text
bulb k ends ON   ⟺   d(k) is odd
```

Starting off, an even number of toggles returns it to off, and an odd number leaves it on.

**Divisors pair up**, `i` with `k / i`, unless `i == k / i`, which happens exactly when `k` is a **perfect square**. Every non-square number has its divisors in pairs, so `d(k)` is even. A perfect square has one unpaired divisor (its square root), so `d(k)` is odd.

```text
k = 36 = 6^2
divisors: (1,36) (2,18) (3,12) (4,9) (6,6)   ← the pair (6,6) collapses to one divisor
d(36) = 9, which is odd   →  bulb 36 ends on
```

```text
k = 12
divisors: (1,12) (2,6) (3,4)                 ← three full pairs, nothing collapses
d(12) = 6, which is even  →  bulb 12 ends off
```

So the bulbs left on are exactly `1^2, 2^2, 3^2, ...` up to `n`. The count of those is the largest integer `m` with `m^2 <= n`, which is `floor(sqrt(n))`.

### Walkthrough

```text
n = 3

perfect squares up to 3: 1
floor(sqrt(3)) = 1

answer = 1
```

```text
n = 10

perfect squares up to 10: 1, 4, 9
floor(sqrt(10)) = 3

answer = 3
```

### Why the direct formula, not a simulation

Simulating `n` rounds over `n` bulbs is `O(n^2)` (or `O(n log n)` with a sieve-style pass), and `n` can be `10^9`. The divisor-pairing argument above replaces the whole simulation with one square root.

### State

```text
n : number of bulbs and rounds
```

### Transitions

```text
answer = floor(sqrt(n))
```

---

## Java

```java
class Solution {
    public int bulbSwitch(int n) {

        // A bulb ends on only if it has an odd number of divisors, which happens
        // only for perfect squares. The count of squares up to n is floor(sqrt(n)).
        return (int) Math.sqrt(n);
    }
}
```

---

## C++

```cpp
class Solution {
public:

    int bulbSwitch(int n) {

        // A bulb ends on only if it has an odd number of divisors, which happens
        // only for perfect squares. The count of squares up to n is floor(sqrt(n)).
        return (int) sqrt((double) n);
    }
};
```

### A floating-point caution

`sqrt` can round a value like `9.0` down to something just under `9` due to floating-point error, and the cast to `int` would then give `8` instead of `9`. A defensive version nudges the result before truncating:

```java
return (int) (Math.sqrt(n) + 1e-7);
```

With `n <= 10^9`, `Math.sqrt` in Java returns a correctly rounded `double` for this range in practice, so the plain cast is standard here. The guarded version is worth knowing for languages or libraries where that guarantee does not hold.

---

# Complexity

```text
Time  : O(log n)    the cost of computing a square root
Space : O(1)
```

---

# Pattern Recognition

```text
Toggle bulb k once for every divisor of k
        ↓
A bulb ends on only when it has an odd number of divisors
        ↓
Divisors pair up (i, k / i) except when i == k / i, i.e. k is a perfect square
        ↓
Count of bulbs left on = count of perfect squares up to n = floor(sqrt(n))
```

### Remember this trigger:

> **Toggle every multiple of `i` in round `i`, for `i` from `1` to `n` → a cell ends "on" exactly when it is a perfect square, because only square numbers have an unpaired divisor. The answer is `floor(sqrt(n))`.**

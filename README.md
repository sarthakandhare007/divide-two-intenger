# divide-two-intenger
This is the classic **“Divide Two Integers”** problem (LeetCode #29).
We must **not use** `*`, `/`, or `%`, and the result must be **truncated toward zero**.

---

## 💡 Key Idea

We simulate division using **bit manipulation** (left shifts) and **subtraction**.

### Why bit shifting?

* `a << b` means `a × 2^b`
* This lets us subtract large chunks efficiently instead of subtracting one-by-one (which would be too slow)

---

## 🧠 Algorithm (Intuition)

1. **Handle overflow**

   * If `dividend = -2^31` and `divisor = -1`, result exceeds `2^31 - 1`
   * Return `INT_MAX`

2. **Determine sign**

   * Result is negative if only one of `dividend` or `divisor` is negative

3. **Work with positive values**

   * Convert both numbers to positive using `Math.abs`

4. **Repeated subtraction using doubling**

   * Keep doubling the divisor (`temp <<= 1`)
   * Subtract the largest doubled value possible from dividend
   * Add the corresponding power of two to the quotient

5. **Apply sign**

6. **Clamp result to 32-bit integer range**

---

## ✅ JavaScript Solution

```js
var divide = function(dividend, divisor) {
  const INT_MAX = 2147483647;
  const INT_MIN = -2147483648;

  // Edge case: overflow
  if (dividend === INT_MIN && divisor === -1) {
    return INT_MAX;
  }

  // Determine sign of result
  const negative = (dividend < 0) ^ (divisor < 0);

  // Work with positive numbers
  let a = Math.abs(dividend);
  let b = Math.abs(divisor);

  let result = 0;

  while (a >= b) {
    let temp = b;
    let multiple = 1;

    // Double temp until it exceeds a
    while (a >= (temp << 1)) {
      temp <<= 1;
      multiple <<= 1;
    }

    a -= temp;
    result += multiple;
  }

  return negative ? -result : result;
};
```

---

## 🧪 Example Walkthrough

### Example 1

**Input:** `dividend = 10`, `divisor = 3`

* 3 × 2 = 6 → subtract
* Remaining = 4
* 3 × 1 = 3 → subtract
* Remaining = 1

➡️ Result = `3`

---

### Example 2

**Input:** `dividend = 7`, `divisor = -3`

* Result sign = negative
* 7 / 3 = 2 (truncate)
  ➡️ Result = `-2`

---

## ⏱️ Time & Space Complexity

* **Time:** `O(log n)` (due to doubling)
* **Space:** `O(1)`

---

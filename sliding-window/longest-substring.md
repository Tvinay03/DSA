# Longest Substring Without Repeating Characters
 
**Pattern:** Sliding Window (variable size) + Hash Map
**Difficulty:** Medium
**Solved by me:** 13 Dec 2026, by hand with no AI, optimal O(n) on the first try
 
---
 
## 1. The problem in simple words
 
You get a string, for example `"abcabcbb"`.
 
Find the **longest piece of letters that sit next to each other** where **no letter repeats**. Return how long that piece is.
 
| Input | Answer | Why |
|---|---|---|
| `"abcabcbb"` | 3 | `"abc"` has no repeats |
| `"bbbbb"` | 1 | only `"b"` |
| `"pwwkew"` | 3 | `"wke"` |
| `"abba"` | 2 | `"ab"` or `"ba"` |
| `""` | 0 | empty string |
 
> "Substring" means the letters must be **next to each other**. `"pwke"` is NOT a substring of `"pwwkew"`.
 
---
 
## 2. The idea, like a story
 
Imagine the string is a **row of kids**, each wearing a letter on their shirt.
 
You hold a **magic window** with two hands:
 
- **Right hand (`right`)** always moves forward and lets the next kid in.
- **Left hand (`left`)** moves forward only when there's trouble.
 
**Rule of the window:** no two kids inside may wear the same letter.
 
You also keep a **notebook (`lastSeenIndex`)** where you write down:
> "Kid with letter `a` was last seen at spot 0."
 
When a new kid comes in:
 
1. Look in the notebook: **"Have I seen this letter before?"**
2. If yes, **"Is that old kid still INSIDE my window?"**
   - **Inside** → trouble! Move the left hand to **one spot after** the old kid, so the old kid leaves.
   - **Outside** (already left earlier) → no trouble, ignore it.
3. Write the new kid's spot in the notebook.
4. Measure the window. If it's the biggest so far, remember it.
 
The biggest window you ever saw is the answer.
 
---
 
## 3. The one tricky line (most people get this wrong)
 
```javascript
if (lastSeenIndex.has(char) && lastSeenIndex.get(char) >= left)
```
 
Why `>= left`?
 
The notebook never erases old entries. So it may say "`a` was at spot 0", but your left hand may already be at spot 2. That old `a` is **no longer in the window**. If you react to it, your left hand would jump **backwards**, which is wrong.
 
**`>= left` means: only react to repeats that are still inside the window.**
 
The string `"abba"` is the test case for this (see the trace below).
 
---
 
## 4. The code (simple and readable)
 
```javascript
var lengthOfLongestSubstring = function(s) {
    const lastSeenIndex = new Map(); // notebook: letter -> last spot seen
    let left = 0;                    // left hand of the window
    let longest = 0;                 // best answer so far
 
    for (let right = 0; right < s.length; right++) {
        const char = s[right];
 
        // Repeat found INSIDE the current window: move left past the old one
        if (lastSeenIndex.has(char) && lastSeenIndex.get(char) >= left) {
            left = lastSeenIndex.get(char) + 1;
        }
 
        // Write down where we saw this letter now
        lastSeenIndex.set(char, right);
 
        // Measure the window
        const windowLength = right - left + 1;
        longest = Math.max(longest, windowLength);
    }
 
    return longest;
};
```
 
**Window length formula:** `right - left + 1`
(If both hands are on the same spot, the length is 1, not 0. That's why it's `+ 1`.)
 
---
 
## 5. Trace 1: `"abba"` (the tricky one)
 
| Step | Char | Notebook before | What happens | Window | Length | Longest |
|---|---|---|---|---|---|---|
| right=0 | a | {} | new letter | `"a"` | 0-0+1 = 1 | 1 |
| right=1 | b | {a:0} | new letter | `"ab"` | 1-0+1 = 2 | 2 |
| right=2 | b | {a:0, b:1} | b at 1, and 1 >= left(0), so it's inside → left = 2 | `"b"` | 2-2+1 = 1 | 2 |
| right=3 | a | {a:0, b:2} | a at 0, but 0 < left(2), so it's outside → **ignore** | `"ba"` | 3-2+1 = 2 | 2 |
 
**Answer: 2**
 
If we forgot `>= left`, at step 4 the left hand would jump back to 1 and give the wrong window `"bba"`, which has a repeat.
 
---
 
## 6. Trace 2: `"abcabcbb"`
 
| right | Char | Repeat inside window? | left | Window | Length | Longest |
|---|---|---|---|---|---|---|
| 0 | a | no | 0 | a | 1 | 1 |
| 1 | b | no | 0 | ab | 2 | 2 |
| 2 | c | no | 0 | abc | 3 | **3** |
| 3 | a | yes (a at 0) → left = 1 | 1 | bca | 3 | 3 |
| 4 | b | yes (b at 1) → left = 2 | 2 | cab | 3 | 3 |
| 5 | c | yes (c at 2) → left = 3 | 3 | abc | 3 | 3 |
| 6 | b | yes (b at 4) → left = 5 | 5 | cb | 2 | 3 |
| 7 | b | yes (b at 6) → left = 7 | 7 | b | 1 | 3 |
 
**Answer: 3**
 
---
 
## 7. Speed and memory
 
- **Time: O(n).** The right hand walks the string once, and the left hand only moves forward.
- **Space: O(k).** k = number of different letters (at most 26 for lowercase, 128 for ASCII).
 
Brute force (check every substring) is O(n³) or O(n²). That's way too slow.
 
---
 
## 8. How to explain it in an interview (say this out loud)
 
1. "I'll use a **sliding window** with two pointers, `left` and `right`, and a **map** of each character's last index."
2. "`right` moves forward one step at a time. If the current char was seen **inside** the window (`lastIndex >= left`), I move `left` to `lastIndex + 1`."
3. "Then I update the map and compute the window length as `right - left + 1`, keeping the max."
4. "The `>= left` check ignores old repeats that are already outside the window. `"abba"` is the example."
5. "It's O(n) time and O(k) space."
 
Start with brute force in one line ("check every substring is O(n²)"), then say "I can do better with a sliding window."
 
---
 
## 9. Mistakes to avoid
 
- Forgetting `>= left` breaks `"abba"`.
- Writing `right - left` instead of `right - left + 1` makes every answer one too small.
- Updating `longest` **before** moving `left` can count a window that still has a repeat.
- Forgetting the empty string `""` → should return 0. (This code handles it, because the loop never runs.)
 
---
 
## 10. Same pattern, practise next
 
| Problem | What changes |
|---|---|
| Maximum sum of k consecutive numbers | Window size is **fixed** at k |
| Minimum size subarray sum | Shrink the window **while** sum >= target |
| Longest repeating character replacement | Window is valid if `length - maxCount <= k` |
| Permutation in string | Fixed window + compare letter counts |
| Minimum window substring | Hardest one: shrink while the window contains all needed letters |
 
**Sliding window in one line:**
> Grow with the right pointer. When the window breaks the rule, move the left pointer until it's fine again. Measure. Repeat.
 

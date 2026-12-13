# 49. Group Anagrams
 
**Pattern:** Hash Map (grouping by a key)
**Difficulty:** Medium
**Folder:** `hash-map/`
 
---
 
## 1. The problem in simple words
 
You get a list of words. Put words that are **anagrams** of each other into the same group.
 
**Anagram** = same letters, same count, different order.
`"eat"`, `"tea"` and `"ate"` are anagrams. They all have one `a`, one `e` and one `t`.
 
```
Input:  ["eat", "tea", "tan", "ate", "nat", "bat"]
Output: [["eat", "tea", "ate"], ["tan", "nat"], ["bat"]]
```
 
(The order of the groups doesn't matter.)
 
---
 
## 2. My two logics
 
1. **Sort both strings.** If both sorted strings match, they are anagrams.
2. **Count the frequency of each character in a string.** If the same frequencies are found, they are also anagrams.
 
**Group Anagrams also works the same way:**
give every word a **key** (the sorted word, or its letter counts).
Words with the **same key** go into the **same group**.
 
---
 
## 3. The idea, like a story
 
Imagine each word is a **kid with a bag of letter blocks**.
 
- You make a **label** for each bag: "1 a, 1 e, 1 t".
- `"eat"`, `"tea"` and `"ate"` all get the **same label**.
- You have a **cupboard (Map)**. Each shelf has a label.
- For every kid: read the label, then go to that shelf.
  - Shelf already there → put the word on it.
  - No shelf yet → make a new empty shelf, then put the word on it.
- At the end, take every shelf out of the cupboard. Those are your groups.
 
---
 
## 4. Code: Logic 2 (count frequencies), the faster one
 
```javascript
// Make a label like "1#0#0#0#1#...": how many a's, b's, c's ... z's
var countFreq = function(str) {
    const counts = new Array(26).fill(0);
 
    for (const char of str) {
        const position = char.charCodeAt(0) - "a".charCodeAt(0); // a=0, b=1 ... z=25
        counts[position]++;
    }
 
    return counts.join("#"); // turn the array into a string so the Map can match it
};
 
var groupAnagrams = function(strs) {
    const groups = new Map(); // label -> list of words
 
    for (const word of strs) {
        const key = countFreq(word);
 
        // No shelf for this label yet: make an empty one
        if (!groups.has(key)) {
            groups.set(key, []);
        }
 
        // Put the word on its shelf
        groups.get(key).push(word);
    }
 
    // Take every shelf out of the cupboard
    return Array.from(groups.values());
};
```
 
---
 
## 5. Code: Logic 1 (sort the word), the simplest one
 
```javascript
var groupAnagrams = function(strs) {
    const groups = new Map();
 
    for (const word of strs) {
        const key = word.split("").sort().join(""); // "tea" -> "aet"
 
        if (!groups.has(key)) {
            groups.set(key, []);
        }
 
        groups.get(key).push(word);
    }
 
    return Array.from(groups.values());
};
```
 
---
 
## 6. Trace: `["eat", "tea", "tan", "ate", "nat", "bat"]`
 
Using sorted keys (easier to read):
 
| Word | Key | Shelf existed? | Cupboard after |
|---|---|---|---|
| eat | aet | no → make it | aet: [eat] |
| tea | aet | yes | aet: [eat, tea] |
| tan | ant | no → make it | aet: [eat, tea], ant: [tan] |
| ate | aet | yes | aet: [eat, tea, ate], ant: [tan] |
| nat | ant | yes | aet: [eat, tea, ate], ant: [tan, nat] |
| bat | abt | no → make it | ... abt: [bat] |
 
**Answer:** `[["eat","tea","ate"], ["tan","nat"], ["bat"]]`
 
---
 
## 7. Mistakes I made the first time (don't repeat these)
 
| Mistake | Why it's wrong | Fix |
|---|---|---|
| `grpFreq.set(key).push(word)` | `set` returns the Map, not the list | use `get(key).push(word)` |
| `if (strs.length <= 1) return strs;` | returns `["a"]`, but the answer must be a list of groups: `[["a"]]` | remove it; the main loop handles it |
| `console.log(grpFreq)` with no `return` | the function returns `undefined` | `return Array.from(groups.values())` |
| Using an **array** as the Map key | arrays are compared by reference, so `[1,0]` and `[1,0]` are different keys | turn it into a **string** with `join("#")` |
| `countFreq` left empty | no key gets made | fill it in (see section 4) |
 
---
 
## 8. Speed and memory
 
n = number of words, k = length of the longest word
 
| Logic | Time | Why |
|---|---|---|
| Count frequency | **O(n · k)** | count each letter once |
| Sort | O(n · k log k) | sorting each word costs k log k |
 
**Space:** O(n · k) to store all the words in the Map.
 
---
 
## 9. How to explain it in an interview (say this out loud)
 
1. "Anagrams have the same letters with the same counts, so I give each word a **key** that's the same for all its anagrams."
2. "The simple key is the sorted word. A faster key is a count of the 26 letters, joined into a string."
3. "I use a **Map from key to list of words**. If the key is new, I create an empty list, then push the word."
4. "At the end I return all the Map's values."
5. "Sorting is O(n · k log k). Counting is O(n · k)."
 
---
 
## 10. Same pattern, practise next
 
| Problem | Idea |
|---|---|
| 242. Valid Anagram | compare the letter counts of 2 words |
| 1. Two Sum | Map from number to index; look for `target - num` |
| 347. Top K Frequent Elements | count with a Map, then pick the biggest counts |
| 128. Longest Consecutive Sequence | use a Set; start only from numbers that have no `num - 1` |
 
**Hash map grouping in one line:**
> Make a key that's the same for things that belong together. Use a Map from key to list. Push each item into its key's list.
 

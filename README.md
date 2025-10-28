
# 🧾 Max Consecutive Ones III — Two Pointer (Sliding Window) Method

## 📖 Problem Statement
You are given a binary array `nums` and an integer `k`.  
You can flip at most `k` zeros to ones.  
Return the **length of the longest contiguous subarray** containing only 1’s after performing at most `k` flips.

**Example:**
```cpp
Input: nums = [1,1,0,0,1,1,1,0,1], k = 2  
Output: 7  
Explanation:  
Flip the two zeros at indices 2 and 3 to get [1,1,1,1,1,1,1,0,1], which has length 7.
````

---

## 💡 Approach

This problem can be solved efficiently using the **two-pointer (sliding window)** approach.

The idea is to maintain a window `[l, r]` that always satisfies the condition:

> Number of zeros inside the window ≤ k

Steps:

1. Expand the window by moving the right pointer `r`.
2. If the current element is `0`, increment the zero counter.
3. If zeros exceed `k`, move the left pointer `l` forward until zeros ≤ `k`.
4. After every valid window, update the maximum length.

---

## 🧠 Algorithm

1. Initialize:

   ```cpp
   l = 0, r = 0
   zeroCount = 0
   maxLen = 0
   ```

2. Traverse the array with `r`:

   * If `nums[r] == 0`, increment `zeroCount`.
   * If `zeroCount > k`, move `l` forward until zeros ≤ `k`.
   * Update `maxLen = max(maxLen, r - l + 1)` after each step.

3. Return `maxLen` as the final answer.

---

## 💻 Code Implementation

```cpp
class Solution {
public:
    int longestOnes(vector<int>& nums, int k) {
        int l = 0, r = 0;
        int zeroCount = 0;
        int maxLen = 0;

        while (r < nums.size()) {
            if (nums[r] == 0)
                zeroCount++;

            // shrink window if zeros exceed k
            while (zeroCount > k) {
                if (nums[l] == 0)
                    zeroCount--;
                l++;
            }

            // valid window — update length
            maxLen = max(maxLen, r - l + 1);
            r++;
        }

        return maxLen;
    }
};
```

---

## ⏱️ Complexity Analysis

| Type      | Complexity | Explanation                                                 |
| --------- | ---------- | ----------------------------------------------------------- |
| **Time**  | O(n)       | Both pointers `l` and `r` traverse the array once.          |
| **Space** | O(1)       | Only constant extra space used (for counters and pointers). |

---

## 🧩 Example Walkthrough

For `nums = [1,1,0,0,1,1,1,0,1]` and `k = 2`:

| Step | l | r | zeroCount | Window                      | maxLen |
| ---- | - | - | --------- | --------------------------- | ------ |
| 1    | 0 | 2 | 1         | [1,1,0]                     | 3      |
| 2    | 0 | 4 | 2         | [1,1,0,0,1]                 | 5      |
| 3    | 0 | 6 | 2         | [1,1,0,0,1,1,1]             | 7      |
| 4    | 0 | 7 | 3         | [1,1,0,0,1,1,1,0] → invalid |        |
| 5    | 2 | 7 | 2         | [0,0,1,1,1,0]               | 6      |

✅ **Final Answer:** 7

---

## 🧩 Key Concepts

* Two Pointers
* Sliding Window
* Window Expansion & Contraction
* Greedy Subarray Optimization

---

**Language:** C++
**Topic:** Sliding Window / Two Pointers
**LeetCode Problem:** [1004. Max Consecutive Ones III](https://leetcode.com/problems/max-consecutive-ones-iii/)


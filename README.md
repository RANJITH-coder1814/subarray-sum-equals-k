# Subarray Sum Equals K (LeetCode 560)

## 🚀 Problem
Given an integer array `nums` and an integer `k`, return the total number of continuous subarrays whose sum equals to `k`.

---

## 🧠 Approach 1: Brute Force (O(n²))

### Idea:
- Generate all subarrays
- Compute sum and check if it equals `k`

### Code:
```cpp
class Solution {
public:
    int subarraySum(vector<int>& nums, int k) {
        int count = 0;

        for(int i = 0; i < nums.size(); i++) {
            int sum = 0;
            for(int j = i; j < nums.size(); j++) {
                sum += nums[j];
                if(sum == k) count++;
            }
        }

        return count;
    }
};

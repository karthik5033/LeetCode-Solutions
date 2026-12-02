# [Topic/Pattern]: Subarray Sums Divisible by K (LeetCode 974)

## Code

```cpp
class Solution {
public:
    int subarraysDivByK(vector<int>& nums, int k) {
        vector<int> count(k, 0);
        count[0] = 1;
        int prefix = 0, res = 0;

        for (int num : nums) {
            prefix = ((prefix + num) % k + k) % k;
            res += count[prefix];
            count[prefix]++;
        }

        return res;
    }
};
```
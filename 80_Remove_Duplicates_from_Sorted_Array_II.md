# [Topic/Pattern]: Remove Duplicates from Sorted Array II (LeetCode 80)

## Code

```cpp
class Solution {
public:
    int removeDuplicates(vector<int>& nums) {
        int k = 0;
        for (int num : nums) {
            if (k < 2 || num != nums[k - 2]) {
                nums[k++] = num;
            }
        }
        return k;
    }
};
```

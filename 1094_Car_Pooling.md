# [Topic/Pattern]: Car Pooling (LeetCode 1094)

## Code

```cpp
class Solution {
public:
    bool carPooling(vector<vector<int>>& trips, int capacity) {
        int stops[1001] = {0};
        for (const auto& t : trips) {
            stops[t[1]] += t[0];
            stops[t[2]] -= t[0];
        }

        int curr = 0;
        for (int i = 0; i <= 1000; i++) {
            curr += stops[i];
            if (curr > capacity) return false;
        }
        return true;
    }
};
```
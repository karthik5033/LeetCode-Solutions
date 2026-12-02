# [Topic/Pattern]: Corporate Flight Bookings (LeetCode 1109)

## Code

```cpp
class Solution {
public:
    vector<int> corpFlightBookings(vector<vector<int>>& bookings, int n) {
        vector<int> diff(n + 1, 0);
        for (const auto& b : bookings) {
            diff[b[0] - 1] += b[2];
            diff[b[1]] -= b[2];
        }

        vector<int> res(n);
        int curr = 0;
        for (int i = 0; i < n; i++) {
            curr += diff[i];
            res[i] = curr;
        }
        return res;
    }
};
```
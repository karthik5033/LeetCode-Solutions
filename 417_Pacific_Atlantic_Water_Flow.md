# [Topic/Pattern]: Pacific Atlantic Water Flow (LeetCode 417)

## Code

```cpp
class Solution {
public:
    vector<vector<int>> pacificAtlantic(vector<vector<int>>& heights) {
        int m = heights.size();
        if (m == 0) return {};
        int n = heights[0].size();

        vector<vector<bool>> pacific(m, vector<bool>(n, false));
        vector<vector<bool>> atlantic(m, vector<bool>(n, false));

        auto dfs = [&](auto& self, int r, int c, vector<vector<bool>>& ocean) -> void {
            ocean[r][c] = true;
            int dirs[4][2] = {{1, 0}, {-1, 0}, {0, 1}, {0, -1}};
            for (auto& d : dirs) {
                int nr = r + d[0], nc = c + d[1];
                if (nr >= 0 && nr < m && nc >= 0 && nc < n && !ocean[nr][nc] && heights[nr][nc] >= heights[r][c]) {
                    self(self, nr, nc, ocean);
                }
            }
        };

        for (int i = 0; i < m; i++) {
            dfs(dfs, i, 0, pacific);
            dfs(dfs, i, n - 1, atlantic);
        }
        for (int j = 0; j < n; j++) {
            dfs(dfs, 0, j, pacific);
            dfs(dfs, m - 1, j, atlantic);
        }

        vector<vector<int>> res;
        for (int i = 0; i < m; i++) {
            for (int j = 0; j < n; j++) {
                if (pacific[i][j] && atlantic[i][j]) {
                    res.push_back({i, j});
                }
            }
        }
        return res;
    }
};
```

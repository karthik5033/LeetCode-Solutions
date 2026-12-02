# [Topic/Pattern]: Spiral Matrix IV (LeetCode 2326)

## Code

```cpp
class Solution {
public:
    vector<vector<int>> spiralMatrix(int m, int n, ListNode* head) {
        vector<vector<int>> matrix(m, vector<int>(n, -1));
        int top = 0, bottom = m - 1, left = 0, right = n - 1;

        while (head && top <= bottom && left <= right) {
            for (int c = left; c <= right && head; c++) {
                matrix[top][c] = head->val;
                head = head->next;
            }
            top++;

            for (int r = top; r <= bottom && head; r++) {
                matrix[r][right] = head->val;
                head = head->next;
            }
            right--;

            for (int c = right; c >= left && head; c--) {
                matrix[bottom][c] = head->val;
                head = head->next;
            }
            bottom--;

            for (int r = bottom; r >= top && head; r--) {
                matrix[r][left] = head->val;
                head = head->next;
            }
            left++;
        }

        return matrix;
    }
};
```
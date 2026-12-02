# [Topic/Pattern]: Merge Nodes in Between Zeros (LeetCode 2181)

## Code

```cpp
class Solution {
public:
    ListNode* mergeNodes(ListNode* head) {
        ListNode* write = head->next;
        ListNode* read = head->next;

        while (read) {
            int sum = 0;
            while (read->val != 0) {
                sum += read->val;
                read = read->next;
            }
            write->val = sum;
            read = read->next;
            write->next = read;
            write = write->next;
        }

        return head->next;
    }
};
```
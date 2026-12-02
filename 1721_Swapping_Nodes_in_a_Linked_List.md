# [Topic/Pattern]: Swapping Nodes in a Linked List (LeetCode 1721)

## Code

```cpp
class Solution {
public:
    ListNode* swapNodes(ListNode* head, int k) {
        ListNode* first = head;
        for (int i = 1; i < k; i++) {
            first = first->next;
        }

        ListNode* slow = head;
        ListNode* fast = first;
        while (fast->next) {
            slow = slow->next;
            fast = fast->next;
        }

        swap(first->val, slow->val);
        return head;
    }
};
```
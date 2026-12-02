# [Topic/Pattern]: Split Linked List in Parts (LeetCode 725)

## Code

```cpp
class Solution {
public:
    vector<ListNode*> splitListToParts(ListNode* head, int k) {
        int n = 0;
        ListNode* curr = head;
        while (curr) {
            n++;
            curr = curr->next;
        }

        int base = n / k, rem = n % k;
        vector<ListNode*> res(k, nullptr);
        curr = head;

        for (int i = 0; i < k && curr; i++) {
            res[i] = curr;
            int size = base + (i < rem ? 1 : 0);
            for (int j = 1; j < size; j++) {
                curr = curr->next;
            }
            ListNode* nxt = curr->next;
            curr->next = nullptr;
            curr = nxt;
        }

        return res;
    }
};
```
# Linked Lists

## Node Definition

```cpp
struct ListNode {
    int val;
    ListNode* next;
    ListNode(int x) : val(x), next(nullptr) {}
};
```

## Essential Operations

```cpp
// Build list from vector
ListNode* build(vector<int> vals) {
    ListNode dummy(0);
    ListNode* cur = &dummy;
    for (int v : vals) {
        cur->next = new ListNode(v);
        cur = cur->next;
    }
    return dummy.next;
}

// Print list
void print(ListNode* head) {
    while (head) {
        cout << head->val;
        if (head->next) cout << " -> ";
        head = head->next;
    }
    cout << "\n";
}

// Length
int length(ListNode* head) {
    int len = 0;
    while (head) { len++; head = head->next; }
    return len;
}
```

## Reverse a Linked List

```cpp
// Iterative — O(n) time, O(1) space
ListNode* reverse(ListNode* head) {
    ListNode* prev = nullptr;
    ListNode* curr = head;
    while (curr) {
        ListNode* next = curr->next;
        curr->next = prev;
        prev = curr;
        curr = next;
    }
    return prev;
}

// Recursive
ListNode* reverseRec(ListNode* head) {
    if (!head || !head->next) return head;
    ListNode* newHead = reverseRec(head->next);
    head->next->next = head;
    head->next = nullptr;
    return newHead;
}
```

## Fast & Slow Pointers (Floyd's Algorithm)

### Detect cycle

```cpp
bool hasCycle(ListNode* head) {
    ListNode* slow = head, *fast = head;
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow == fast) return true;
    }
    return false;
}
```

### Find cycle start

```cpp
ListNode* detectCycle(ListNode* head) {
    ListNode* slow = head, *fast = head;
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
        if (slow == fast) {
            slow = head;           // reset one pointer to head
            while (slow != fast) {
                slow = slow->next;
                fast = fast->next;
            }
            return slow;           // cycle start
        }
    }
    return nullptr;
}
```

### Middle of list

```cpp
ListNode* findMiddle(ListNode* head) {
    ListNode* slow = head, *fast = head;
    while (fast && fast->next) {
        slow = slow->next;
        fast = fast->next->next;
    }
    return slow;  // for even-length list: second middle
}
```

## Merge Two Sorted Lists

```cpp
ListNode* mergeSorted(ListNode* l1, ListNode* l2) {
    ListNode dummy(0);
    ListNode* cur = &dummy;
    while (l1 && l2) {
        if (l1->val <= l2->val) { cur->next = l1; l1 = l1->next; }
        else                    { cur->next = l2; l2 = l2->next; }
        cur = cur->next;
    }
    cur->next = l1 ? l1 : l2;
    return dummy.next;
}
```

## Remove Nth Node from End

```cpp
ListNode* removeNthFromEnd(ListNode* head, int n) {
    ListNode dummy(0);
    dummy.next = head;
    ListNode* fast = &dummy, *slow = &dummy;
    for (int i = 0; i <= n; i++) fast = fast->next;
    while (fast) { slow = slow->next; fast = fast->next; }
    slow->next = slow->next->next;
    return dummy.next;
}
```

## Reorder List

```cpp
// Reorder: L0 → Ln → L1 → Ln-1 → L2 → Ln-2 ...
void reorderList(ListNode* head) {
    if (!head || !head->next) return;

    // 1. Find middle
    ListNode* slow = head, *fast = head;
    while (fast->next && fast->next->next) {
        slow = slow->next;
        fast = fast->next->next;
    }

    // 2. Reverse second half
    ListNode* second = reverse(slow->next);
    slow->next = nullptr;

    // 3. Merge two halves
    ListNode* first = head;
    while (second) {
        ListNode* tmp1 = first->next, *tmp2 = second->next;
        first->next = second;
        second->next = tmp1;
        first = tmp1;
        second = tmp2;
    }
}
```

## Dummy Head Pattern

Use a dummy node before head to simplify edge cases (empty list, modifying head).

```cpp
ListNode dummy(0);
dummy.next = head;
ListNode* prev = &dummy;
// ... manipulate list ...
return dummy.next;  // new head
```

## LRU Cache (Doubly Linked List + Hash Map)

```cpp
struct DLLNode {
    int key, val;
    DLLNode* prev;
    DLLNode* next;
    DLLNode(int k, int v) : key(k), val(v), prev(nullptr), next(nullptr) {}
};

class LRUCache {
    int capacity;
    unordered_map<int, DLLNode*> cache;
    DLLNode* head;  // dummy head (LRU end)
    DLLNode* tail;  // dummy tail (MRU end)

    void remove(DLLNode* node) {
        node->prev->next = node->next;
        node->next->prev = node->prev;
    }

    void insertFront(DLLNode* node) {
        node->next = tail;
        node->prev = tail->prev;
        tail->prev->next = node;
        tail->prev = node;
    }

public:
    LRUCache(int cap) : capacity(cap) {
        head = new DLLNode(0, 0);
        tail = new DLLNode(0, 0);
        head->next = tail;
        tail->prev = head;
    }

    int get(int key) {
        if (!cache.count(key)) return -1;
        remove(cache[key]);
        insertFront(cache[key]);
        return cache[key]->val;
    }

    void put(int key, int value) {
        if (cache.count(key)) remove(cache[key]);
        else if (cache.size() == capacity) {
            DLLNode* lru = head->next;
            remove(lru);
            cache.erase(lru->key);
            delete lru;
        }
        cache[key] = new DLLNode(key, value);
        insertFront(cache[key]);
    }
};
```

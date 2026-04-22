# Sorting Algorithms

## Complexity Overview

| Algorithm | Best | Average | Worst | Space | Stable |
|-----------|------|---------|-------|-------|--------|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) | No |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | Yes |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) | Yes |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) | No |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) | O(1) | No |
| Counting Sort | O(n+k) | O(n+k) | O(n+k) | O(k) | Yes |
| Radix Sort | O(nk) | O(nk) | O(nk) | O(n+k) | Yes |

## Merge Sort — O(n log n) guaranteed

```cpp
void merge(vector<int>& arr, int left, int mid, int right) {
    vector<int> tmp(right - left + 1);
    int i = left, j = mid + 1, k = 0;
    while (i <= mid && j <= right)
        tmp[k++] = (arr[i] <= arr[j]) ? arr[i++] : arr[j++];
    while (i <= mid)  tmp[k++] = arr[i++];
    while (j <= right) tmp[k++] = arr[j++];
    for (int x = 0; x < tmp.size(); x++) arr[left + x] = tmp[x];
}

void mergeSort(vector<int>& arr, int left, int right) {
    if (left >= right) return;
    int mid = left + (right - left) / 2;
    mergeSort(arr, left, mid);
    mergeSort(arr, mid + 1, right);
    merge(arr, left, mid, right);
}
```

**Use when:** Stable sort needed, linked lists, external sort (data doesn't fit in memory).

## Quick Sort — O(n log n) average

```cpp
int partition(vector<int>& arr, int left, int right) {
    int pivot = arr[right];
    int i = left - 1;
    for (int j = left; j < right; j++) {
        if (arr[j] <= pivot) swap(arr[++i], arr[j]);
    }
    swap(arr[++i], arr[right]);
    return i;
}

void quickSort(vector<int>& arr, int left, int right) {
    if (left >= right) return;
    int p = partition(arr, left, right);
    quickSort(arr, left, p - 1);
    quickSort(arr, p + 1, right);
}

// Randomized pivot to avoid O(n²) worst case
void quickSortRand(vector<int>& arr, int left, int right) {
    if (left >= right) return;
    int pivotIdx = left + rand() % (right - left + 1);
    swap(arr[pivotIdx], arr[right]);
    int p = partition(arr, left, right);
    quickSortRand(arr, left, p - 1);
    quickSortRand(arr, p + 1, right);
}
```

**Use when:** Average-case performance matters, in-place needed.

## Insertion Sort — O(n²), great for small/nearly sorted arrays

```cpp
void insertionSort(vector<int>& arr) {
    for (int i = 1; i < arr.size(); i++) {
        int key = arr[i], j = i - 1;
        while (j >= 0 && arr[j] > key) {
            arr[j + 1] = arr[j];
            j--;
        }
        arr[j + 1] = key;
    }
}
```

## Counting Sort — O(n+k), for integers in small range

```cpp
void countingSort(vector<int>& arr, int maxVal) {
    vector<int> count(maxVal + 1, 0);
    for (int x : arr) count[x]++;
    int idx = 0;
    for (int v = 0; v <= maxVal; v++)
        while (count[v]--) arr[idx++] = v;
}
```

## STL Sort

```cpp
#include <algorithm>

vector<int> v = {5, 2, 8, 1};
sort(v.begin(), v.end());                               // ascending
sort(v.begin(), v.end(), greater<int>());               // descending
sort(v.begin(), v.end(), [](int a, int b){ return a > b; }); // custom

stable_sort(v.begin(), v.end());   // preserves relative order of equals

// Sort by multiple keys
sort(people.begin(), people.end(), [](const Person& a, const Person& b) {
    if (a.age != b.age) return a.age < b.age;
    return a.name < b.name;
});

// Partial sort — get smallest k elements sorted
partial_sort(v.begin(), v.begin() + k, v.end());

// nth_element — O(n) average, puts kth element in place
nth_element(v.begin(), v.begin() + k, v.end());
```

## Counting Inversions (Merge Sort variation)

An inversion is a pair `(i, j)` where `i < j` but `arr[i] > arr[j]`.

```cpp
long long mergeCount(vector<int>& arr, int left, int right) {
    if (left >= right) return 0;
    int mid = (left + right) / 2;
    long long count = mergeCount(arr, left, mid) + mergeCount(arr, mid+1, right);

    vector<int> tmp;
    int i = left, j = mid + 1;
    while (i <= mid && j <= right) {
        if (arr[i] <= arr[j]) {
            tmp.push_back(arr[i++]);
        } else {
            count += mid - i + 1;   // all remaining left elements form inversions
            tmp.push_back(arr[j++]);
        }
    }
    while (i <= mid)  tmp.push_back(arr[i++]);
    while (j <= right) tmp.push_back(arr[j++]);
    for (int x = 0; x < tmp.size(); x++) arr[left+x] = tmp[x];
    return count;
}
```

## When to Use Which Sort

| Situation | Best Choice |
|-----------|-------------|
| General purpose | `std::sort` (introsort) |
| Need stable sort | `std::stable_sort` (merge sort) |
| Nearly sorted | Insertion sort |
| Small range integers | Counting sort |
| Large integers, many digits | Radix sort |
| Linked list | Merge sort |
| Find kth element | `std::nth_element` |

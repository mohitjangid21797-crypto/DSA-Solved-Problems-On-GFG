## 01. Sum of Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/sum-all-array-elements/1)

### Problem Description

**Task:** Given an integer array arr[], return the sum of all elements of arr.Examples:Input: arr[] = [1, 2, 3, 4]

#### Examples

##### Example 1

- **Output:**
```text
10
```
- **Explanation:** 1 + 2 + 3 + 4 = 10.

##### Example 2

- **Input:**
```text
arr[] = [1, 3, 3]
```
- **Output:**
```text
7
```
- **Explanation:** 1 + 3 + 3 = 7.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (5)

#### Solution 1 (C)

- **Submitted:** 2026-12-02 17:01:26
- **Status:** Correct
- **Marks:** 0

```c
int arraySum(int arr[], int size) {
    // code here
    int  sum  = 0;
    for(int i = 0 ; i<size ; i++)
    sum+=arr[i];
    
    return sum;
}
```

#### Solution 2 (C)

- **Submitted:** 2026-12-02 17:01:18
- **Status:** Correct
- **Marks:** 0

```c
int arraySum(int arr[], int size) {
    // code here
    int  sum  = 0;
    for(int i = 0 ; i<size ; i++)
    sum+=arr[i];
    
    return sum;
}
```

#### Solution 3 (C)

- **Submitted:** 2026-09-26 19:55:33
- **Status:** Correct
- **Marks:** 0

```c
class Solution {
  public:
    int arraySum(vector<int>& arr) {
        // code here
        int sum = 0;
        for(int i = 0 ; i<arr.size() ; i++)
        sum+=arr[i];
        return sum;
    }
};
```

#### Solution 4 (C)

- **Submitted:** 2026-09-26 19:53:56
- **Status:** Correct
- **Marks:** 0

```c
class Solution {
  public:
    int arraySum(vector<int>& arr) {
        // code here
        int sum = 0;
        for(int i = 0 ; i<arr.size() ; i++)
        sum+=arr[i];
        return sum;
    }
};
```

#### Solution 5 (C)

- **Submitted:** 2026-09-26 19:42:54
- **Status:** Correct
- **Marks:** 0

```c
class Solution {
  public:
    int arraySum(vector<int>& arr) {
        // code here
        int sum = 0;
        for(int i = 0 ; i<arr.size() ; i++)
        sum+=arr[i];
        return sum;
    }
};
```

*Generated on: 12/2/2026, 5:17:04 PM*
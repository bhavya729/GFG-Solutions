## 01. Right-Angled Number Triangle Pattern

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/right-angled-number-triangle/1)

### Problem Description

**Task:** Given a number n. The task is to print Right-Angled Number Triangle with n lines.

> **Note:** There is a space between two adjacent number in the pattern.

#### Examples

##### Example 1

- **Input:**
```text
n = 4 1 1 2 1 2 3 1 2 3 4
```
- **Explanation:** For n = 4 there are 4 rows in the output and the number of elements increases with an increase in the row.

##### Example 2

- **Input:**
```text
n = 5 Output: 1 1 2 1 2 3 1 2 3 4 1 2 3 4 5
```
- **Explanation:** For n = 5 there are 5 rows in the output and the number of elements increases with an increase in the row.

#### Constraints

- **1.** `1 ≤ n ≤ 20`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n^2)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-12-26 18:09:21
- **Status:** Correct
- **Marks:** 1

```cpp
#include <iostream>
using namespace std;

int main() {
    int n;
    cin >> n;

    // code here
    
for (int i=1;i<=n;i++){
    for(int j=1;j<=i;j++){
        cout<<j;
        cout<<" ";
    }
    cout<<endl;
}
    return 0;
}
```

*Generated on: 26/12/2026, 6:09:31 pm*
Today I Learned: Sorting in C++

Today I learned how to sort elements in C++ using the built-in "sort()" function.

Code

#include <bits/stdc++.h>
using namespace std;

int main() {
    vector<int> arr = {5, 2, 8, 1, 3};

    sort(arr.begin(), arr.end());

    for (int x : arr) {
        cout << x << " ";
    }

    return 0;
}

Output

1 2 3 5 8

Key Points

- "sort()" sorts elements in ascending order by default.
- "arr.begin()" points to the first element.
- "arr.end()" points just after the last element.
- Time Complexity: O(n log n).

What I Learned

C++ provides a built-in sorting function that makes sorting arrays and vectors easy.

Today I Learned: Minimum Decreasing Subsequences

C++ Code

class Solution {
  public:
    int minDecreasingSub(vector<int>& arr) {
        vector<int> tails;

        for (int x : arr) {
            auto it = upper_bound(tails.begin(), tails.end(), x);

            if (it == tails.end()) {
                tails.push_back(x);
            } else {
                *it = x;
            }
        }

        return tails.size();
    }
};

Explanation

1. Create a tails vector

vector<int> tails;

It stores the smallest possible ending values for non-decreasing subsequences of different lengths.

2. Traverse the array

for (int x : arr)

Process every element one by one.

3. Apply Binary Search

auto it = upper_bound(tails.begin(), tails.end(), x);

"upper_bound()" finds the first element strictly greater than "x".

4. Update tails

if (it == tails.end()) {
    tails.push_back(x);
} else {
    *it = x;
}

- If no greater element exists, extend the subsequence length.
- Otherwise, replace the found element with "x".

5. Return the answer

return tails.size();

The size represents the length of the longest non-decreasing subsequence, which equals the minimum number of strictly decreasing subsequences needed to partition the array.

Example

Input:

arr = [5, 2, 4, 3, 1]

One possible partition into decreasing subsequences:

- [5, 2, 1]
- [4, 3]

Output:

2

Complexity Analysis

- Time Complexity: O(n log n)
- Space Complexity: O(n)

Key Takeaway

"upper_bound()" helps calculate the longest non-decreasing subsequence efficiently using binary search.

Concepts learned: Greedy Algorithm, Binary Search, LNDS, "upper_bound()", Subsequences.

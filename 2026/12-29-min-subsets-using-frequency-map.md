Today I Learned: Minimum Subsets Using Frequency Map

Problem

Find the minimum number of subsets required such that no subset contains duplicate elements.

C++ Code

class Solution {
public:
    int minSubsets(vector<int>& arr) {
        unordered_map<int, int> freq;

        int ans = 0;

        for (int x : arr) {
            freq[x]++;
            ans = max(ans, freq[x]);
        }

        return ans;
    }
};

Explanation

1. Create an "unordered_map" to store the frequency of each element.
2. Traverse the array using a range-based for loop.
3. "freq[x]++" increases the frequency of the current element.
4. "ans = max(ans, freq[x])" keeps track of the highest frequency.
5. Return "ans".

Example

Input:

arr = [1, 2, 2, 3, 3, 3]

Frequency:

- 1 → 1 time
- 2 → 2 times
- 3 → 3 times

Output:

3

Complexity Analysis

- Time Complexity: O(n) average
- Space Complexity: O(k), where k is the number of distinct elements.

Key Takeaway

The minimum number of subsets equals the maximum frequency of any element because duplicate occurrences must be placed in different subsets.

Concepts learned: Hash Map, Frequency Counting, "unordered_map", "max()".

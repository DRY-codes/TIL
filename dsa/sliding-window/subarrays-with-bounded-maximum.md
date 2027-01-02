# Number of Subarrays with Bounded Maximum

## Problem
Given an integer array `arr` and two integers `l` and `r`, count the number of contiguous subarrays whose **maximum element** lies in the range `[l, r]`.

## C++ Code

```cpp
#include <vector>
using namespace std;

class Solution {
public:
    int atMost(vector<int>& arr, int k) {
        int left = 0;
        int ans = 0;

        for (int right = 0; right < arr.size(); right++) {
            if (arr[right] > k) {
                left = right + 1;
            }
            ans += right - left + 1;
        }

        return ans;
    }

    int countSubarrays(vector<int>& arr, int l, int r) {
        return atMost(arr, r) - atMost(arr, l - 1);
    }
};

Today I Learned: Minimum Time Using Greedy Algorithm

Problem

Find the minimum time required for all people to cross a bridge when at most two people can cross at a time, and they need a torch to cross.

C++ Code

class Solution {
public:
    int minTime(vector<int>& times) {
        sort(times.begin(), times.end());

        int n = times.size();
        int ans = 0;

        while (n > 3) {
            int option1 = times[0] + 2 * times[1] + times[n - 1];

            int option2 = 2 * times[0] + times[n - 2] + times[n - 1];

            ans += min(option1, option2);

            n -= 2;
        }

        if (n == 3) {
            ans += times[0] + times[1] + times[2];
        }
        else if (n == 2) {
            ans += times[1];
        }
        else if (n == 1) {
            ans += times[0];
        }

        return ans;
    }
};

Explanation

Step 1: Sorting

Sort the array in ascending order so that the fastest and slowest crossing times are easy to access.

Step 2: Two Greedy Strategies

When more than 3 people remain, compare two strategies.

Option 1:

times[0] + 2 * times[1] + times[n-1]

- The two fastest people cross.
- The fastest person returns.
- The two slowest people cross.
- The second-fastest person returns.

Option 2:

2 * times[0] + times[n-2] + times[n-1]

- The fastest person crosses with the slowest.
- The fastest person returns.
- The fastest person crosses with the second-slowest.
- The fastest person returns.

Choose the strategy with minimum cost using "min()".

Step 3: Reduce the Problem

n -= 2;

Two slowest people have crossed. Repeat for the remaining people.

Step 4: Handle Remaining People

- 3 people: Add the sum of their crossing times.
- 2 people: Add the slower person's time.
- 1 person: Add that person's time.

Complexity Analysis

- Time Complexity: O(n log n), due to sorting.
- Space Complexity: O(1) auxiliary space, excluding sorting implementation details.

Key Takeaway

Greedy algorithms make locally optimal choices. Here, we compare two possible strategies and select the one with the smaller crossing cost.

Concepts learned: Greedy Algorithm, Sorting, Array, Optimization, "min()".

Today I Learned: Array Rotation Using Fenwick Tree

C++ Code

class Solution {
public:
    vector<int> rotation(int n) {
        vector<int> ans(n, 0);
        vector<int> bit(n + 1, 0);

        // Initially, all positions are available
        for (int i = 1; i <= n; i++) {
            bit[i] += 1;
            int j = i + (i & -i);
            if (j <= n)
                bit[j] += bit[i];
        }

        // Find position of kth available element
        auto findKth = [&](int k) {
            int pos = 0;

            for (int step = 1 << 20; step > 0; step >>= 1) {
                int next = pos + step;

                if (next <= n && bit[next] < k) {
                    k -= bit[next];
                    pos = next;
                }
            }

            return pos + 1;
        };

        int start = 0;

        for (int k = 1; k <= n; k++) {
            int remaining = n - k + 1;

            int target = (start + k) % remaining;

            int pos = findKth(target + 1);

            ans[pos - 1] = k;

            // Remove this position
            for (int i = pos; i <= n; i += i & -i) {
                bit[i]--;
            }

            if (remaining > 1)
                start = target % (remaining - 1);
        }

        return ans;
    }
};

Concepts Used

1. Fenwick Tree (BIT)

A Binary Indexed Tree efficiently maintains prefix sums and supports updates.

- "bit[i]" stores frequency information.
- Initially, every position is available.
- Removing a position decreases its frequency.

2. Lowbit Operation

i & -i

This extracts the lowest set bit of "i".

It helps navigate the Fenwick Tree efficiently.

3. Finding the Kth Available Position

auto findKth = [&](int k)

This function finds the position of the kth available element using binary lifting on the Fenwick Tree.

4. Calculating the Target

int target = (start + k) % remaining;

Calculates the target index among the remaining available positions.

5. Removing a Position

for (int i = pos; i <= n; i += i & -i) {
    bit[i]--;
}

Updates the Fenwick Tree after selecting a position.

Complexity Analysis

- Time Complexity: O(n log n)
  
  - Initialization: O(n)
  - Finding positions: O(log n) per iteration
  - Updating the tree: O(log n) per iteration

- Space Complexity: O(n)
  
  - Answer array and Fenwick Tree.

Key Takeaway

Fenwick Tree helps efficiently find the kth available position and update the remaining positions without repeatedly traversing the entire array.

Concepts learned: Fenwick Tree, Binary Indexed Tree, Binary Lifting, Prefix Sums, Greedy Selection, Modular Arithmetic.

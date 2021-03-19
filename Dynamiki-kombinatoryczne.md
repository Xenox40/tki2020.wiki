# Wydawanie reszt na x sposobów i k-ta podzielna przez 3 #
```c++
#include <bits/stdc++.h>

using namespace std;

typedef long long LL;
typedef pair<int, int> PII;
const int N = 1e6;

// 1, k, k^2, k^3, ...
// na ile sposobów wydasz n

// k = 2
// n = 5

// dp[1] = 1
// dp[2] = 2
// dp[3] = 2
// dp[4] = 4
// dp[5] = 4
// dp[6] = 6

// // k, k^2, k^3, ...n = k * n/k
// // 1, k, k^2, ... n/k

// dp[n] = dp[n-1] // dla n % k != 0
// dp[n] = dp[n-1] + dp[n/k] // dla n % k == 0

// n/k = 1 + 1 + 1 + k + k + k^2
// n   = k + k + k + k^2 + k^2 + k^3

void zlicz(LL k) {
    int n = 20;
    k++;
    vector<vector<LL>> dp(n, vector<LL> (3));

    dp[0][0] = 1;
    for(int i = 0;i <= 9;++i)
        dp[1][i%3]++;

    //d4932874982
    for(int i = 2;i < n;++i) {
        for(int r = 0;r < 3;++r) {
            for(int d = 0;d <= 9;++d) {
                dp[i][r] += dp[i-1][(r - d + 333333) % 3];
            }
        }
    }
    int rem = 0;
    string res = "";
    for(int i = n - 1;i > 0;--i) {
        for(int d = 0;d <= 9;++d) {
            LL x = dp[i-1][(3 - rem - d + 33333333) % 3];
            if(x >= k) {
                rem += d; rem %= 3;
                res += '0' + d;
                break;
            }
            else
                k -= x;
        }
    }

    while(res[0] == '0')
        res.erase(res.begin());

    cout << res << "\n";
}

int main() {
    zlicz(3);
    return 0;
}
```

Link do kodu z zeszłego roku: [gist](https://gist.github.com/Xenox40/8bd20b99743c1971075b1d4fdbce24c1)
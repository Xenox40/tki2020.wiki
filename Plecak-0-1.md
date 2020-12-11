# Dyskretny problem plecakowy bez odtwarzania wyniku #

```c++
#include <bits/stdc++.h>

using namespace std;

typedef long long LL;
typedef pair<LL, LL> PII;
const int N = 1e6;

int main() {
    ios::sync_with_stdio(0);
    cin.tie(nullptr);
    int n, W;
    cin >> n >> W;
    vector<PII> in(n);
    vector<vector<LL>> dp(2, vector<LL> (W+5));

    for(auto &I : in)
        cin >> I.first >> I.second;

    for(int i = 1;i <= n;++i) {
        LL w = in[i - 1].first;
        LL u = in[i - 1].second;
        for(int j = 1;j <= W;++j) {
            if(j < w)
                dp[i&1][j] = dp[(i&1)^1][j];
            else
                dp[i&1][j] = max( dp[(i&1)^1][j], dp[(i&1)^1][j - w] + u);
        }
    }

    cout << dp[n&1][W] << "\n";

    return 0;
}
```
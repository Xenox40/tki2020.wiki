# Pokrycie wierzchołkowe - kod z kółka #
```c++
#include <bits/stdc++.h>

using namespace std;

typedef long long LL;
const int N = 1e6;

vector<vector<int>> g(N);
vector<LL> dp1(N);
vector<LL> dp2(N);
vector<LL> cost(N);

void dfs(int s, int p) {
    dp2[s] = cost[s];
    for(auto I : g[s]) {
        if(I != p) {
            dfs(I, s);
            dp1[s] += dp2[I];
            dp2[s] += dp1[I];
        }
    }
    dp1[s] = min(dp1[s], dp2[s]);
}


int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    int n, q, a, b;
    cin >> n;

    for(int i = 1;i <= n;++i) {
        cin >> cost[i];
    }

    for(int i = 0;i < n-1;++i) {
        cin >> a >> b;
        g[a].push_back(b);
        g[b].push_back(a);
    }

    dfs(1, 0);

    cout << dp1[1] << "\n";

    return 0;
}
```
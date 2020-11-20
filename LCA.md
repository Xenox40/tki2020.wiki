# Lowest Common Ancestor #

```c++
#include <bits/stdc++.h>

using namespace std;

const int N = 5e5+5;
const int K = 21;

vector<vector<int>> g(N);
int ancestor[N][K];
vector<int> d(N);

void dfs(int s, int p) {
    ancestor[s][0] = p;
    d[s] = d[p] + 1;
    for(auto &I : g[s]) {
        if(I != p) {
            dfs(I, s);
        }
    }
}

void makeAncestor(int n) {
    for(int k = 1;k < K;k++) {
        for(int x = 1;x <= n;++x) {
            ancestor[x][k] = ancestor[ancestor[x][k-1]][k-1];
        }
    }
}

int LCA(int a, int b) {
    if(d[a] < d[b]) swap(a, b);
    for(int k = K-1;k >= 0;--k) {
        if(d[ancestor[a][k]] >= d[b])
            a = ancestor[a][k];
    }

    if(a == b)
        return a;

    for(int k = K-1;k >= 0;--k) {
        if(ancestor[a][k] != ancestor[b][k]) {
            a = ancestor[a][k];
            b = ancestor[b][k];
        }
    }

    return ancestor[a][0];
}


int main() {
    ios::sync_with_stdio(0);
    //cin.tie(0);

    int n, q, a, b;
    cin >> n >> q;

    for(int i = 0;i < n-1;++i) {
        cin >> a >> b;
        g[a].push_back(b);
        g[b].push_back(a);
    }

    dfs(0, 0);
    makeAncestor(n);

    while(q --> 0) {
        cin >> a >> b;
        cout << d[a] + d[b] - 2 * d[LCA(a, b)] << "\n";
    }

    return 0;
}
```
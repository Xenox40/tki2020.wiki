# Aktualizacje i zapytania na poddrzewach #

```c++
#include <bits/stdc++.h>

using namespace std;

typedef long long LL;
typedef pair<int, int> PII;
const int N = 1e6;
const int BASE = 1 << 21;

vector<vector<int>> g(N);
vector<PII> preOrder(N);
vector<int> cost(N);
int pre = 1;

struct MinTree
{
    vector<int> values;
    MinTree() {
        values.resize(2 * BASE);
    }

    void update(int x, int v) {
        x += BASE;
        values[x] = v;
        
        while(x != 0) {
            x >>= 1;
            values[x] = values[2 * x] + values[2 * x + 1];
        }
    }

    int query(int a, int b) {
        a += BASE;
        b += BASE;
        int res = min(values[a], values[b]);
        
        while(a / 2 != b / 2) {
            if(a % 2 == 0)  res = min(res, values[a+1]);
            if(b % 2 == 1)  res = min(res, values[b-1]);
            a >>= 1, b >>= 1;
        }
        return res;
    }
};


void dfs(int s, int p) {
    preOrder[s].first = pre++;
    for(auto I : g[s]) {
        if(I != p) {
            dfs(I, s);
        }
    }
    preOrder[s].second = pre - 1;
}

int main() {
    MinTree tree;
    int n, q, a, b;
    cin >> n >> q;

    for(int i = 1;i <= n;++i) {
        cin >> cost[i];
    }

    for(int i = 0;i < n-1;++i) {
        cin >> a >> b;
        g[a].push_back(b);
        g[b].push_back(a);
    }

    dfs(1, 0);

    for(int i = 1;i <= n;++i) {
        tree.update(preOrder[i].first, cost[i]);
    }

    char type;
    while(q --> 0) {
        cin >> type >> a;

        if(type == 'Q') {
            cout << tree.query(preOrder[a].first, preOrder[a].second) << "\n";
        }
        else {
            cin >> b;
            tree.update(preOrder[a].first, b);
        }
    }

    return 0;
}
```
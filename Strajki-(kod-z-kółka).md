# Przykładowa implementacja zadania Strajki #

### Plagiat będzie dyskwalifikowany ###

```c++
#include <bits/stdc++.h>

using namespace std;

const int N = 5e5+5;

vector<vector<int>> g(N);
vector<int> parent(N);
vector<int> activeChildren(N);
vector<bool> isBlocked(N);

void dfs(int s, int p) {
    parent[s] = p;
    for(auto &I : g[s]) {
        if(I != p) {
            dfs(I, s);
            ++activeChildren[s];
        }
    }
}

int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);

    int n, m, a, b, res = 1;
    cin >> n;

    for(int i = 0;i < n-1;++i) {
        cin >> a >> b;
        g[a].push_back(b);
        g[b].push_back(a);
    }

    dfs(1, 0);
    isBlocked[0] = true;

    cin >> m;
    while(m --> 0) {
        cin >> a;
        if(a > 0) {
            isBlocked[a] = true;
            activeChildren[parent[a]]--;
            res += activeChildren[a];
            if(isBlocked[parent[a]])
                --res;
        }
        else {
            a *= -1;
            isBlocked[a] = false;
            activeChildren[parent[a]]++;
            res -= activeChildren[a];
            if(isBlocked[parent[a]])
                ++res;
        }

        cout << res << "\n";
    }


    return 0;
}

```

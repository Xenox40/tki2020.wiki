# Przyciski - rozwiązanie za pomocą drzewa przedział-punkt #

```c++
#include <bits/stdc++.h>

using namespace std;

const int M = 1 << 21;
vector<int> sumT(2*M);

void update(int a, int b, int v) {
    a += M;
    b += M;
    sumT[a] = v;
    if(a != b) {
        sumT[b] = v;
    }

    while(a/2 != b/2) {
        if(a%2 == 0)
            sumT[a+1] = v;
        if(b%2 == 1)
            sumT[b-1] = v;
        a /= 2;
        b /= 2;
    }
}

int query(int x) {
    x += M;
    int res = sumT[x];
    while(x != 1) {
        x /= 2;
        res = max(res, sumT[x]);
    }
    return res;
}

int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    int n, m, x, maxT = 0;
    cin >> n >> m;

    while(m --> 0) {
        cin >> x;
        if(x == n+1) {
            update(1, n, maxT);
        }
        else {
            int t = query(x);
            update(x, x, t+1);
            maxT = max(maxT, t+1);
        }
    }

    for(int i = 1;i <= n;++i)
        cout << query(i) << " ";
    cout << "\n";

    return 0;
}
```
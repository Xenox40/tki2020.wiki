# Drzewo sum typu przedział-punkt #

```c++
#include <bits/stdc++.h>

using namespace std;

const int M = 1 << 20;
vector<int> sumT(2*M);

void update(int a, int b, int v) {
    a += M;
    b += M;
    sumT[a] += v;
    if(a != b) {
        sumT[b] += v;
    }

    while(a/2 != b/2) {
        if(a%2 == 0)
            sumT[a+1] += v;
        if(b%2 == 1)
            sumT[b-1] += v;
        a /= 2;
        b /= 2;
    }
}

int query(int x) {
    x += M;
    int res = sumT[x];
    while(x != 1) {
        x /= 2;
        res += sumT[x];
    }
    return res;
}

int main() {
    int q, type, a, b, v;
    cin >> q;

    while(q --> 0) {
        cin >> type;
        if(type == 0) {
            cin >> a >> b >> v;
            update(a, b, v);
        }
        else {
            cin >> a;
            cout << query(a) << "\n";
        }
    }

    return 0;
}
```
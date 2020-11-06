# Drzewo sum typu punkt-przedział #

```c++
#include <bits/stdc++.h>

using namespace std;

const int M = 1 << 20;
vector<int> sumT(2*M);

void update(int x, int v) {
    x += M;
    sumT[x] += v;
    while(x != 1) {
        x /= 2;
        sumT[x] = sumT[2*x] + sumT[2*x+1];
    }
}

int query(int a, int b) {
    a += M;
    b += M;
    int res = sumT[a];
    if(a != b) {
        res += sumT[b];
    }
    while(a/2 != b/2) {
        if(a%2 == 0)
            res += sumT[a+1];
        if(b%2 == 1)
            res += sumT[b-1];
        a /= 2;
        b /= 2;
    }
    return res;
}

int main() {
    int q, type, a, b;
    cin >> q;

    while(q --> 0) {
        cin >> type >> a >> b;
        if(type == 0) {
            update(a, b);
        }
        else {
            cout << query(a, b) << "\n";
        }
    }

    return 0;
}
```

## Wersja ze strukturą ##
```c++
#include <bits/stdc++.h>

using namespace std;

const int M = 1 << 20;

struct SumTree {
    vector<int> values;
    SumTree() {
        values.resize(2*M);
    }
    void update(int x, int v) {
        x += M;
        values[x] += v;
        while(x != 1) {
            x >>= 1;
            values[x] = values[x<<1] + values[x<<1^1];
        }
    }

    int query(int a, int b) {
        a += M;
        b += M;
        int res = values[a];
        if(a != b) {
            res += values[b];
        }
        while(a>>1 != b>>1) {
            if(a&1 == 0)
                res += values[a+1];
            if(b&1 == 1)
                res += values[b-1];
            a >>= 1;
            b >>= 1;
        }
        return res;
    }
};

SumTree sumT;

int main() {
    int q, type, a, b;
    cin >> q;

    while(q --> 0) {
        cin >> type >> a >> b;
        if(type == 0) {
            sumT.update(a, b);
        }
        else {
            cout << sumT.query(a, b) << "\n";
        }
    }

    return 0;
}
```

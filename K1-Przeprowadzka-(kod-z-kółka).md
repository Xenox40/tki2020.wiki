# Przykładowa implementacja zadania Przeprowadzka #
### Plagiat będzie dyskwalifikowany ###

```c++
#include <bits/stdc++.h>

using namespace std;

typedef long long LL;
typedef pair<int, int> PII;
const int N = 1e6;

bool ok(LL capacity, int trucksLimit, const vector<int> &books) {
    LL ct = 0;
    int trucks = 1;
    for(int i = 0;i < (int)books.size();++i) {
        ct += books[i];
        if(books[i] > capacity)
            return false;
        if(ct > capacity) {
            ++trucks;
            ct = books[i];
        }
    }
    if(trucks <= trucksLimit)
        return true;
    return false;
}

void solve() {
    int n, k;
    cin >> n >> k;

    vector<int> books(n);

    for(int i = 0;i < n;++i)
        cin >> books[i];

    LL minR = 0, maxR = 1e18, mid, res = 0;
    while(minR <= maxR) {
        mid = (minR+maxR)/2;
        if(ok(mid, k, books)) {
            res = mid;
            maxR = mid-1;
        }
        else {
            minR = mid+1;
        }
    }
    cout << res << "\n";
}

int main() {
    ios::sync_with_stdio(0);

    int Z;
    cin >> Z;

    while(Z --> 0)
        solve();

    return 0;
}
```
# Przykładowe rozwiązanie #
```c++
#include <bits/stdc++.h>

using namespace std;

typedef long long LL;

const int D = 200;
const int S = 200;
const int M = 200;

const LL MAXV = 1e18;

LL dp[D+5][S+5][M+5];
int powBase[D+5];

int s, m, q;

void add(LL &a, LL &b) {
    a += b;
    a = min(a, MAXV);
}

void query(LL k) {
    string res;
    int sum = s;
    int mod = 0;

    if(dp[D][s][0] < k) {
        cout << "NIE\n";
        return;
    }

    for(int i = D;i > 0;--i) {
        for(int d = 0;d <= 9;++d) {
            //25 (7) - 2 = 5
            int newSum = sum - d;
            //1 - 2 = 2 (mod 3)
            int newMod = ((mod - d*powBase[i-1]) % m + m) % m; // mod - d * powBase[i-1] === x
            if(dp[i-1][newSum][newMod] < k)
                k -= dp[i-1][newSum][newMod];
            else {
                res += '0'+d;
                mod = newMod;
                sum = newSum;
                break;
            }
        }
    }

    while(res[0] == '0')
        res.erase(res.begin());

    if(res.empty())
        cout << 0 << "\n";
    else
        cout << res << "\n";
}

int main() {
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin >> s >> m >> q;

    powBase[0] = 1;
    for(int i = 1;i <= D;++i) {
        powBase[i] = powBase[i-1]*10 % m;
    }

    ///Zliczanie
    dp[0][0][0] = 1;
    for(int i = 0;i <= D;++i) {
        for(int j = 0;j <= s;++j) {
            for(int r = 0;r < m;++r) {
                for(int d = 0;d <= 9;++d) {
                    //25
                    add(dp[i+1][j+d][(r+d*powBase[i]) % m], dp[i][j][r]);   // [ilosc cyfr][suma cyfr][modulo m]
                }
            }
        }
    }

    LL k;
    while(q --> 0) {
        cin >> k;
        query(k);
    }

    return 0;
}
```
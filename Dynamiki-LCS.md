# Kod z kółka o dynamikach #

```c++
#include <bits/stdc++.h>

using namespace std;

const int MOD = 123456789;

int house(const vector<vector<int>> &houses) {
    vector<vector<int>> dp(2, vector<int> (3));
    int cur, prev;
    for(int i = 0;i < houses.size();++i) {
        cur = i & 1, prev = (i & 1) ^ 1;
        dp[cur][0] = min(dp[prev][1], dp[prev][2]) + houses[i][0];
        dp[cur][1] = min(dp[prev][0], dp[prev][2]) + houses[i][1];
        dp[cur][2] = min(dp[prev][0], dp[prev][1]) + houses[i][2];
    }
    int res = min(dp[cur][0], min(dp[cur][1], dp[cur][2]));
    return res;
}

inline void count_pass(int n, const vector<vector<int>> &m) {
    vector<vector<int>> dp(2, vector<int> (26));
    for(int i = 0;i < 26;++i)   dp[0][i] = 1;
    int cur, prev;
    for(int i = 1;i < n;++i) {
        cur = i & 1, prev = (i & 1) ^ 1;
        for(int a = 0;a < 26;++a) {
            dp[cur][a] = 0;
            for(int b = 0;b < 26;++b) {
                if(!m[b][a]) {
                    dp[cur][a] = (dp[cur][a] + dp[prev][b]) % MOD;
                }
            }
        }
    }
    int res = 0;
    for(int i = 0;i < 26;++i) {
        res = (res + dp[cur][i]) % MOD;
    }
    cout << res << "\n";
}

void lcs(const string &s1, const string &s2) {
    vector<vector<int>> dp(s1.size()+1, vector<int> (s2.size() + 1));
    for(int i = 0;i < s1.size();++i) {
        for(int j = 0;j < s2.size();++j) {
            dp[i + 1][j + 1] = max(dp[i][j + 1], dp[i + 1][j]);
            if(s1[i] == s2[j])
                dp[i + 1][j + 1] = dp[i][j] + 1;
        }
    }
    cout << dp[s1.size()][s2.size()] << "\n";

    stack<char> res;
    for(int i = s1.size(), j = s2.size();i && j;) {
        if(dp[i][j] == dp[i][j-1])  --j;
        else if(dp[i][j] == dp[i-1][j]) --i;
        else {
            res.push(s1[i - 1]);
            --i, --j;
        }
    }
    while(!res.empty()) {
        cout << res.top();
        res.pop();
    }
    cout << "\n";
}

int main() {
    // vector<vector<int>> test = {{0, 1, 2}, {2, 1, 3}, {4, 0, 3}};
    // cout << house(test) << endl;
    ios::sync_with_stdio(0);
    cin.tie(nullptr);
    // string s1, s2;
    // cin >> s1 >> s2;
    // lcs(s1, s2);
    int n, k;
    char a, b;
    vector<vector<int>> m(26, vector<int> (26));

    cin >> n >> k;

    while(k --> 0) {
        cin >> a >> b;
        m[a - 'a'][b - 'a'] = 1;
    }

    count_pass(n, m);

    return 0;
}
```
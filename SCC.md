# Przykładowa implementacja znajdowania silnie spójnych składowych #

```c++
#include<bits/stdc++.h>
using namespace std;
const int N = 1e6;
 
vector<vector<int>> g(N);
vector<vector<int>> gT(N);
stack<int> topsort;
 
bool visited[N];
bool visited2[N];
int sccNR[N];
int nSCC = 0;
 
void dfs(int s)
{
    visited[s] = true;
    for(auto I : g[s])
    {
        if(!visited[I])
            dfs(I);
    }
    topsort.push(s);
}
 
void dfs2(int s)
{
    sccNR[s] = nSCC;
    visited2[s] = true;
    for(auto I : gT[s])
    {
        if(!visited2[I])
            dfs2(I);
    }
}
 
int32_t main(){
    ios::sync_with_stdio(false);
    int n, m, a, b;
    cin >> n >> m;
 
    for(int i = 0;i < m;++i)
    {
        cin >> a >> b;
        g[a].push_back(b);
        gT[b].push_back(a);
    }
    for(int i = 0;i < n;++i)
    {
        if(!visited[i])
            dfs(i);
    }
    while(!topsort.empty())
    {
        int s = topsort.top();
        topsort.pop();
        if(!visited2[s])
        {
            ++nSCC;
            dfs2(s);
        }
    }
 
    cout << "W grafie mamy " << nSCC << " silnie spojnych skladowych" << endl;
    for(int i = 0;i < n;++i)
    {
        cout << "Wierzcholek " << i << " nalezy do silnie spojnej skladowej nr " << sccNR[i] << endl;
    }
 
    return 0;
}
```
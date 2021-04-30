# Problem zliczania punktów należących do podanych prostokątów O(n lg n) #

```c++
#include <bits/stdc++.h>

using namespace std;

const int N = 1e6;

struct Point {
    int x, y;
};


struct Event {
    int type; //0 - rectangle starts, 1 - point, 2 - rectangle ends
    int id;
    Point st, en;

    bool operator<(const Event &p) {
        if(st.x == p.st.x) {
            if(type == p.type)
                return st.y < p.st.y;
            return type < p.type;
        }
        return st.x < p.st.x;
    }
};

const int M = 1 << 20;
int t[2*M];

int query(int a, int b) {
    a += M;
    b += M;

    int res = t[a];
    if(a != b)
        res += t[b];

    while(a/2 != b/2) {
        if(a%2 == 0) res += t[a+1]; //if((a&1) == 0)
        if(b%2 == 1) res += t[b-1];
        a /= 2;
        b /= 2;
    }

    return res;
}

void insert(int a, int v) {
    a += M;

    while(a != 0) {
        t[a] += v;
        a /= 2; // a >>= 1;
    }
}


int main()
{
    int n, m, x1, x2, y1, y2;
    cin >> n >> m;

    vector<Event> events(n+n+m);
    vector<int> res(n);

    for(int i = 0;i < n;++i) {
        cin >> x1 >> y1 >> x2 >> y2;

        events[2*i].type = 0;
        events[2*i].id = i;
        events[2*i].st = {x1, y1};
        events[2*i].en = {x1, y2};

        events[2*i+1].type = 2;
        events[2*i+1].id = i;
        events[2*i+1].st = {x2, y1};
        events[2*i+1].en = {x2, y2};

    }

    for(int i = 0;i < m;++i) {
        cin >> x1 >> y1;

        events[n+n+i].type = 1;
        events[n+n+i].st = {x1, y1};
    }

    sort(events.begin(), events.end());

    for(Event e : events) {
        // cout << e.type << " " << e.st.y << " " << e.en.y << endl;
        if(e.type == 0) {
            res[e.id] = query(e.st.y, e.en.y);
        }
        else if(e.type == 1) {
            insert(e.st.y, 1);
        }
        else {
            res[e.id] = query(e.st.y, e.en.y) - res[e.id];
        }
    }

    for(int I : res) {
        cout << I << " ";
    }
    cout << endl;

    return 0;
}
```
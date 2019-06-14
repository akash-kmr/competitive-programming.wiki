We will tackle the given problem:
[XMAS](https://www.spoj.com/problems/XMAS/)

```
using ll = long long;
const int N = 100000;
ll val[63];
bool vis[63];
int n;

void add(ll a){
    for(int i = 62; i>=0; i--){
        if(a&(1LL<<i)){
            if(vis[i]) a^=val[i];
            else{
                vis[i] = true;
                val[i] = a;
                return;
            }
        }
    }
}

int main(){
    cin>>n;
    ll a;
    for(int i = 0; i<63; i++) vis[i] = false;
    for(int i = 0; i<n; i++) {
            cin>>a;
            add(a);
    }
    a = 0;
    for(int i = 62; i>=0; i--){
        if(a&(1LL<<i)) continue;
        if(!vis[i]) continue;
        a^=val[i];
    }
    cout<<a;
}
```

So some problems that come to my mind while understanding the solution:

Why xoring the numbers whose vis[i] is true will only give numbers that can be obtained by xoring subsets of the given array?
> Because every element in val[i] where vis[i] is true(lets call those pivots) is a combination of elements in the subarray.

Why we can create every subset xor from these pivots?
> Think of a fixed element why we can create that and use this thought

Why the total number of elements that can be obtained from xoring pivots is equal to 2^(no. of elements in the pivot)?
> Let us fixed a particular number which is a xor combination of some subset in the array. We can claim that there is only one way to mimic that number using pivots. And that completes the solution
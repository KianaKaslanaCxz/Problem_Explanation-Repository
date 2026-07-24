# TJ:[P4341](https://www.luogu.com.cn/problem/P4341)

## 前言

换个地方写题解，感觉会好读一点吧……（自己造的）

## 题目大意

给定一个长度为$N$的$01$字符串，要求找出所有出现次数大于$1$的子串（即重复出现的子串），按子串的字典序从小到大，每行输出一个整数，表示该子串的出现次数。

**注意**：*同一个子串可能有不同长度，不同子串算不同的，即使出现次数相同也要分别输出。（这比较的关键）*

## 算法

直接使用$height$数组，它的定义：_表示排名为$i$的后缀与排名为$i−1$的后缀的最长公共前缀长度。_

定义很清晰，使用很方便，
对于排名$i$（从2开始，因为1没有前驱），它与前一个后缀的公共前缀长度是 $height[i]$。而 $height[i-1]$ 是前一对的公共前缀。
对于长度$L$满足：  
$$
\Bbb{height[i-1] < L \le height[i]}
$$
这些长度是**第一次在排名$i$处“出现”的连续区间**，也就是以前的后缀虽然可能有相同前缀，但长度没到这个值，而现在在这个排名处，公共前缀延长到了 $height[i]$ 。

对于每一个这样的$L$，我们向右找到第一个不满足$height[k]≥L$的位置$k$，那么从$i$到$k-1$的所有后缀的前$L$个字符都相同，出现次数就是$k-i+1$。

由于我们严格按排名顺序处理，且每次只处理“新出现”的长度范围，这样就能保证：

每个子串只在它第一次作为某个公共前缀的“新增”长度时被统计，且所有出现次数$>1$的子串都会被某个$height$段覆盖。

**最重要的是字典序正确**，因为我们按排名从小到大处理，先处理排名小的后缀，它们对应的子串字典序更小，所以输出自然有序。

剩下的就是：
$$
\color{blue}{理论成立,} \; \color{red}{实践开始!}
\\ \color{yellow}{先打模板（已打6次），} \; \color{purple}{再想算法！}\\
\color{green}{致敬：} \, \color{orange}{\frak{Jack}你今天三连了吗}
$$

## $\Bbb{AC \; CODE}$

```cpp
# include <bits/stdc++.h>
# define int long long
# define st { ios::sync_with_stdio(false); cin.tie(0); cout.tie(0); }
# define fsh { cout<<endl; cout.flush(); return 0; }
using namespace std; 
const int N=5e5+100; 
int n,m,wa[N],wb[N],wv[N],c[N],sa[N];
int height[N],rk[N];  
string s; 
void DA() { 
    int *x=wa,*y=wb; 
    x[n+1]=y[n+1]=0; 
    for(int i=0;i<n;i++) ++c[x[i+1]=s[i]]; 
    for(int i=2;i<=m;i++) c[i]+=c[i-1]; 
    for(int i=n;i>=1;i--) sa[c[x[i]]--]=i; 
    for(int j=1,p=1;p<n;j=(j<<1),m=p) { 
        p=0; 
        for(int i=n-j+1;i<=n;i++) y[++p]=i; 
        for(int i=1;i<=n;i++) if(sa[i]>j) y[++p]=sa[i]-j; 
        for(int i=1;i<=n;i++) wv[i]=x[y[i]]; 
        for(int i=1;i<=m;i++) c[i]=0; 
        for(int i=1;i<=n;i++) c[wv[i]]++; 
        for(int i=2;i<=m;i++) c[i]+=c[i-1]; 
        for(int i=n;i>=1;i--) sa[c[wv[i]]--]=y[i]; 
        swap(x,y); p=1; x[sa[1]]=1; 
        for(int i=2;i<=n;i++) {
            x[sa[i]]=(y[sa[i-1]]==y[sa[i]]&&y[sa[i-1]+j]==y[sa[i]+j])?p:++p; 
        }
    }
}
void clacheight() {
    for(int i=1;i<=n;i++) rk[sa[i]]=i;
    for(int i=1,k=0,j;i<=n;height[rk[i++]]=k) {
        if(rk[i]==1) { k=0; continue; }
        for((k?k--:0),j=sa[rk[i]-1];(max(i,j)+k<=n)&&s[i+k-1]==s[j+k-1];k++); 
    } 
}
signed main() { 
    st; cin>>n>>s;  
    m=127; DA(); clacheight(); 
    for(int i=2;i<=n;i++) {
		for(int j=height[i-1]+1,k=i;j<=height[i]; j++) {
			while(height[k]>=j) k++;
			cout<<k-i+1<<endl;
		}
	}
    fsh; 
} 
```

$\frak{All \, done!}$
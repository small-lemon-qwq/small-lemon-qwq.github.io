---
title: 速理于的域GD值预C处基快：解题
date: 2026-12-08 13:32:20
tags: [Algorithm]
---

{% btn https://www.luogu.com.cn/problem/P5435, 题目传送门, question fa-question-circle, 洛谷 P5435 %}

目前最优解。

我们要对于所有的 $i,j$ 求 $\gcd(a_i,b_j)$，这个看起来就很好乱搞。

我们思考一下什么是“最大公因数”，不难发现，可以拆为“最大”与“公因数”，于是我们尝试枚举所有 $a_i$ 与 $b_j$ 公因数。

<!--more-->

进一步，这相当于先枚举 $a_i$ 的所有因数，再枚举 $b_j$ 的所有因数。考虑开一个值域桶，将 $i$ 丢进所有 $a_i$ 因数的位置，$j$ 丢进所有 $b_j$ 因数的位置。这样的话，如果我们发现一个 $x$ 在桶中对应的位置同时出现了 $i$ 和 $j$，就意味着 $x|\gcd(a_i,b_j)$。使用经典讨论，从大到小枚举 $x$，枚举 $(i,j)$，每次只将还没有计算出 $\gcd(a_i,b_j)$ 的 $(i,j)$ 的 $\gcd$ 设为 $x$，自动解决了“最大”的问题，而且还出现了一个可以均摊优化时间复杂度的地方。

考虑怎么用这个东西来优化时间复杂度。

显然，我们可以暴力枚举 $i$，对于 $j$，只需要找到所有还没有算出答案的，考虑 `bitset`，把所有的 $j$ 放到一个 `bitset` 里。对于每一个 $i$，再用 `bitset` 记录一下当前有多少个 $j$ 没有被算出答案，然后与一下，再访问 `bitset` 的每个为 $1$ 的元素，瓶颈在于 `bitset` 的与。

设 $D=\max\limits_{i=1}^Vd(i)$，可以发现，每个 $i$ 至多只会被枚举 $D$ 遍。所以这个做法的时间复杂度应该就是 $O(n^2+\frac{n^2D}w+V{\color{gray}+n\sqrt{V}})$，这里的 $n\sqrt{V}$ 是求因数的时间复杂度，我写的暴力分解，显然可以更优。

{% note info 代码大概长这样 %}
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,a[5005],b[5005],ans[5005][5005];
bitset<5005>t[5005];
constexpr int mod=998244353;
vector<int>v[1000005];
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		for(int j=1;j*j<=a[i];j++){
			if(a[i]%j==0){
				v[j].push_back(i);
				if(j*j!=a[i])v[a[i]/j].push_back(i);
			}
		}
	}
	for(int i=1;i<=n;i++){
		cin>>b[i];
		for(int j=1;j*j<=b[i];j++){
			if(b[i]%j==0){
				v[j].push_back(-i);
				if(j*j!=b[i])v[b[i]/j].push_back(-i);
			}
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			t[i][j]=1;
		}
	}
	for(int x=1000000;x>=1;x--){
		bitset<5005>f;
		vector<int>v2;
		for(int i:v[x]){
			if(i>0)v2.push_back(i);
			else f[-i]=1;
		}
		if(!v2.size())continue;
		for(int i:v2){
			bitset<5005>g=f&t[i];
			for(int j=g._Find_first();j<g.size();j=g._Find_next(j)){
				ans[i][j]=x;
				t[i][j]=0;
			}
		}
	}
	for(int i=1;i<=n;i++){
		int sum=0;
		for(int j=n;j>=1;j--){
			sum+=ans[i][j];
			sum=1ll*sum*i%mod;
		}
		cout<<sum<<'\n';
	}
	return 0;
}
```
{% endnote %}

然后就会发现，空间限制 32.00MB，显然这个 `ans` 数组会爆空间。

怎么办呢？考虑 `bitset` 的好朋友，分块，直接对 $b$ 分块处理，不难发现，只要块长 $B\ge \Theta(w)$，时间复杂度就都是一样的，于是取 $B=w$，空间就下来了，空间上唯一的瓶颈就是 `vector<int>[1000005]`，但是这个甚至没有爆空间。于是就可以过了，代码不放了。

{% note info 如果对 `vector` 不放心 %}
可以手写 `vector`，注意可能必须使用指针才行，静态数组无法释放空间，但是指针可以。STL 的 `vector` 猜测一下应该是三个指针，分别是 `begin`，`end` 以及最多能放到哪个指针后需要扩容（或者一个 `begin` 和两个 `size_t` 类型的 `size`），相当于 $6$ 个 `int`，手写的话可以把 `size` 换成 `int` 类型，相当于 $4$ 个 `int`，能省下 8MB。
{% endnote %}

 #cs/dsa

### Coins Change Problem
Greedy solution does not work

Suppose:
```
Coins = [9, 6, 5, 1]
V = 12
minCoins = [0, 1, 2, 3, 4, 1, 1, 2, 3, 1, 2,   2,   ]
index =    [0, 1, 2, 3, 4, 5, 6, 7, 8, 9 ,10, 11, 12]

minCoins[12] = 1 + min(minCoins[12 - 9], minCoins[12 - 6] + minCoins[12 -5] + minCoins[12 - 1])
```

Optimal Substructure
minCoins[v] {
0 if v= 0;
inf if v>0 and v < c[i] for all i
min(1<i<n) c[i] < v ( 1+ minCoins[v - c[i]]) otherwise
}

```
Coin_change_aux(c[1..n], v)
if v = 0, return 0 
if memo[v] = null 
	min_coins = infinity 
	for i in 1 to n 
		if c[i] <= v 
			min_coins = min(min_coins, 1 + coin_change_aux(c, v-c[i])) 
	memo[v] = min_coins 
return memo[v]

c = [9, 6, 5, 1]
```


### Unbounded Knapsack
This is basically the mincoin problem. Imagine you have a backpack with capacity C. There are N items with value V and weight W. Whats the maximum value you can get with capacity C.

overlapping problem = {the maximum value with capacity Ci}

Recurence = { 
dp 0 = 0 if i = 0
dp i = max(dp i-1 , dp(i - Wj) + Vj) if Wj < Ci for 1<= j <= i
}



### O/1 Knapsack
Similar but you can only choose a single item once. not repeated 
overlapping problem = {the maximum value with capacity C when selecting  items up to i}

recurrence = {
dp 0,c = 0 if i = 0
dp (i, c) = max(dp(i-1, c), vi + dp(i-1, c- wi))
}

### Edit Distance


dp i,j = 0 if i = 0 or j = 0 
dp i,j = min( dp i-1, j-1  + (1 if Si = Sj) // changing letters
dp(i-1, j) + 1 // deleting
dp(i, j-1) + 1 // inserting
)
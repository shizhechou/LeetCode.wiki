# **292. Nim Game**
You are playing the following Nim Game with your friend: There is a heap of stones on the table, each time one of you take turns to remove 1 to 3 stones. The one who removes the last stone will be the winner. You will take the first turn to remove the stones.

Both of you are very clever and have optimal strategies for the game. Write a function to determine whether you can win the game given the number of stones in the heap.

For example, if there are 4 stones in the heap, then you will never win the game: no matter 1, 2, or 3 stones you remove, the last stone will always be removed by your friend.

解題思路 :
根據題意，可以歸納出以下限制
1. 每人可以拿 1 ~ 3顆石頭
2. 兩人交互拿石頭
3. 拿到最後一顆的人獲勝

n ∈ [1,3] 時先手必勝
n ∈ [4], 後手必勝
n ∈ [5,7] 時，基於 n == 4 情況下，先手必勝
n ∈ [8], 後手必勝

依據規律，只要是4的倍數時先手必輸，所以程式只需判斷 n mod 4 == 0

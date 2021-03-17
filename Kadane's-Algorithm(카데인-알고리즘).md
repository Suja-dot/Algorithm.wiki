Array = [-2,1,-3,4,-1,2,1,-5,4]
Answer = [4,-1,2,1] 의 합인 6

특정 Array가 주어졌을 때 연속적인 부분 Array의 최대 합을 구하는 문제

### Problem link : https://leetcode.com/problems/maximum-subarray/



***


**Kadane's Algorithm**은 이 문제를 `O(n)`으로 푸는 방법이다.

i는 0부터 Array size 만큼을 돌면서 아래와 같이 동작한다.

`Array[i] = max(Array[i],Array[i-1]+Array[i])`

(_Array[i]는 Array[i]의 값을 포함하는 subArray의 최대합을 의미한다. 즉 Array[i-1] 이전 까지의 최대합에 자기자신의 값을 더한 값이 현재 자신의 값보다 크면 이전 SubArray는 max 합의 SubArray에 포함시키지 않아도 된다는 것을 의미한다._)

[-2,1,-3,4,-1,2,1,-5,4] 의 예시를 보자 제일먼저 Array[0] 의 값이 -2인 음수이므로 이 값을 포함하는 것보다 포함하지않는 빈 SubArray의 합이 더 큰 것으로 간주한다.

> i=0 ::
> Answer=[]

> i=1 ::
> Array[i] (1) == Array[i]+Array[i-1] (1)
> Answer=[1]

> i=2 ::
> Array[i] (-3) < Array[i]+Array[i-1] (-2)
> Answer=[1,-3]

> i=3 ::
> Array[i] (4) > Array[i]+Array[i-1] (2)
> Answer=[4]

> i=4 ::
> Array[i] (-1) < Array[i]+Array[i-1] (3)
> Answer=[4,-1]

> i=5 ::
> Array[i] (2) < Array[i]+Array[i-1] (5)
> Answer=[4,-1, 2]

> i=6 ::
> Array[i] (1) < Array[i]+Array[i-1] (6)
> Answer=[4,-1, 2, 1]

> i=7 ::
> Array[i] (-5) < Array[i]+Array[i-1] (1)
> Answer=[4,-1, 2, 1, -5]

> i=8 ::
> Array[i] (4) < Array[i]+Array[i-1] (5)
> Answer=[4,-1, 2, 1, -5, 4]

이후, 이 값들이 저장되어있는 배열을 한번 훑어서 최대 값을 찾아낼 수 있다.
> i=0, maxSum = 0

> i=1, maxSum = 1

> i=2, maxSum = 1

> i=3, maxSum = 4

> i=5, maxSum = 4

> i=6, maxSum = 6

> i=7, maxSum = 6

> i=8, maxSum = 6


***
_@Dynamic Programming_

_개인적인 풀이 방식과 검색을 통해 작성된 페이지라 잘못된 내용이 존재할 수도 있으며 이는 이후 업데이트를 통해 수정될 수 있음_
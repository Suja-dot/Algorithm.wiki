## Problem ::

https://www.hackerrank.com/challenges/largest-rectangle/problem?h_l=interview&playlist_slugs%5B%5D=interview-preparation-kit&playlist_slugs%5B%5D=stacks-queues

히스토그램이 주어졌을 때 최대 직사각형의 넓이를 구하는 문제

## Solving ::

Using Stack,
i번째 막대 높이가 i+1번째 막대 높이보다 작은경우 -> Stack push

i번째 막대 높이를 기준으로 넓이를 구할때 이 높이 보다 큰 막대는 무조건 넓이를 구하는데 들어갈 수 있으므로

i번째 막대 높이가 i+1번째 막대 높이보다 높은 경우 -> i+1번째 막대 높이보다 작거나 같은 높이가 나올때까지 stack에서 element를 빼서 넓이를 구해줌

이때 넓이는 아래 둘의 곱으로 구해준다.

세로 h[stack pop]

가로 i+1 - stack peek(pop후) - 1

![largest rectengle](https://user-images.githubusercontent.com/79191046/114123855-25ffd280-992e-11eb-8ab0-ef591803e00f.png))


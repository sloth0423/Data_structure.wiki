 책을 안 읽고 문제만 푸신 분들도 있는 것 같아 최대한 모든 내용을 이해한 후 풀어보고 다른 분들의 답들도 확인해 본 뒤 이 글을 적습니다.

물론 제 풀이도 오답이 당연히 있을 것이고, 오답에 대한 피드백은 적극적으로 수용하겠습니다.

읽어주셔서 감사합니다.

**PS: 제가 마크다운 문법을 잘 몰라 메모장에 쓰던대로 적다보니 {} 사이의 코드들이 따로 적힌 것 같이 표시되는 현상이 발생했습니다. 양해 부탁드립니다.**
# 연습문제 정답

1. 5개

2. 스택

3. 순환호출의 순차번호

4. 스택이 허용하는 한도

5. 함수가 최초로 전달받은 매개변수를 그대로 사용하는 자기자신을 호출하기 때문에 종료조건에 도달할 수 없다.

6. 종료조건이 없다.

7. 직관적으로 5 4 3 2 1과 15가 나올 것 같지만 마지막에 sum(0)이 호출되기 때문에 아래와 같은 결과가 나오게 됩니다.

 출력되는 내용:

 5

 4

 3

 2

 1

 0

반환값: 16

8. 출력되는 내용:

5

4

3

2

1

0

반환값: 95



9. 출력되는 내용:

10

7

4

1

-2

반환값: 3

10. 출력되는 내용:

1

2

3

4

5

11. 7개

12. 출력되는 내용:

​

evisrucer

13. 정답은 여러가지가 나올 수 있을 것 같습니다.

예시:
```
int sum(int n){

  if (n < 1) return 0;

  else return n + sum(n-1);

}
```
14. 예시:
```
float sum(int n){

  if (n < 1) return 0;

  else return (float) 1/n + sum(n-1);

}
```
15. 함수가 자기 자신을 호출 할 때 (fib(n-1))을 먼저 호출하기 때문에 fib(n-1)로 인하여 호출된 함수들이 무조건 먼처 출력되게 됩니다. 

출력되는 결과:

fib6 is called.

fib5 is called.

fib4 is called.

fib3 is called.

fib2 is called.

fib1 is called.

fib0 is called.

fib1 is called.

fib2 is called.

fib1 is called.

fib0 is called.

fib3 is called.

fib2 is called.

fib1 is called.

fib0 is called.

fib1 is called.

fib4 is called.

fib3 is called.

fib2 is called.

fib1 is called.

fib0 is called.

fib1 is called.

fib2 is called.

fib1 is called.

fib0 is called.

16. 예시:
```
int sum(int n){

  int rslt = 0;

  for (int i = 1; i < n; i++){

    rslt += i;

  }

  return rslt;

}
```
17. 순환함수 예시:
```
int bi_co(int n, int k){

  if (k == 0 or k == n) return 1;

  else if (k < n and k > 0) return bi_co(n-1, k-1) + bi_co(n-1, k);

}
```
반복함수 예시:
```
int bi_co(int n, int k){

  int n1 = 1;

  int n2 = 1;

  for( int i = n; i > k; i--){

    n1 *= i;

    n2 *= i - k;

  }

  return n1 / n2;

}
```
반복함수로 만들 때는 조합을 이용하여 구했습니다.

18-(a). (처음에 Ackermann 함수가 뭔지 몰라 무작정 대입하여 구해보려 했으나 자꾸 A(1,A(1,A(0,A(-1,2))))가 나와 다음에 어떻게 해야할지 몰라 문제가 잘못 만들어진 줄 알았는데 인터넷에 검색해보니 A(m,n) = A(m-2, A(m,n-1)) m,m >=1 에서 m-2 부분이 m-1이었습니다. 또한, 이 문제는 무작정 계산하다보면 수백번의 계산을 하여야 하므로 교재의 피보나치 수열 부분에서 언급이 된대로 작은 부분을 먼저 계산해 놓는 것이 좋습니다.)

A(0,1) =2

A(1,0) = A(0,1) = 2

A(1,1) = A(0,A(1,0)) = A(0,2) = 3

A(1,2) = A(0,A(1,1) = A(0,3) = 4

A(2,1) = A(1,A(2,0)) = A(1,A(1,1)) = A(1,3) = A(0,A(1,2)) = A(0,4) = 5

이런 식으로 앞의 계산의 결과를 미리 구해놓은 뒤 뒤의 계산을 할 때 사용하면 무작정 계산하는 것보다 시간을 줄일 수 있습니다.

답:

A(3,2) = 29

A(2,3) = 9

18-(b). 예시:
```
int ackermann (int m, int n){

  if (m == 0) return n + 1;

  else if (n == 0) return ackermann(m - 1, 1);

  else return ackermann(m-1,ackermann(m, n - 1));

}
```
18-(c). **저에게는 너무 어려운 문제여서 다른 분들이 푼 방법을 인터넷을 통해 보았는데 확실히 제대로 읽지 않으셨는지 함수 안에 자신을 호출하는 부분(순환 or 재귀)이 들어있었습니다. 제대로 된 정답을 찾을 수 없어 나라도 꼭 재귀(순환)을 사용하지 않고 풀어야겠다고 다짐한 계기가 되었습니다.**
```
int ackermann(int m, int n){

  int stack[4092];

  stack[0] = m;

  stack[1] = n;

  int last = 1;

  int length = 2;

  while (length != 1){

    if(stack[last] == 0){

      stack[last] += 1;

      stack[last - 1] -= 1;

    }

    else if ( stack[last -1] == 0){

      stack[last - 1] = stack[last] + 1;

      stack[last] = 0;

      last -= 1;

      length -= 1;

    }

    else{

      stack[last + 1] = stack[last] -1;

      stack[last] = stack[last - 1];

      stack[last - 1] -= 1;

      last += 1;

      length += 1;

    }

    return stack[0];

}
```
**PS: 솔직히 더 깔끔하고 멋진 답이 많을 것 같으나 제 머리로 최대한 쥐어짜본 결과물입니다. 저와 다른 방법으로 푸신 분들이 있으시다면 여러분들의 정답이 맞습니다. (4092라는 숫자는 VS에서 이 함수를 만들 수 있는 최댓값을 넣은 것 입니다. 숫자 자체의 큰 의미는 없습니다.)**

19. 두 경우의 프로그램을 짜본 뒤 수행시간을 돌려보아도 거의 비슷한 시간이 나옵니다. 하지만 데이터의 크기를 늘리자니 시스템이 정해놓은 재귀의 깊이를 초과한 깊이는 실행이 안될 뿐더러 컴파일러 자체적으로 최적화를 하기 때문에 수행 시간의 차이가 제대로 보이지 않았습니다. 그래서 저의 생각(+ 다른 분들의 정답)을 적어보자면 반복적인 피보나치 수열 프로그램의 수행시간은 O(n)의 시간복잡도를, 순환적인 피보나치 수열 프로그램의 수행시간은 O(2^n)의 시간복잡도를 가지게 될 것 같습니다.

20-(1). 팩토리얼 계산 문제에서는 순환호출이 일어날때마다 가장 큰 숫자를 제외한 나머지 숫자들을 곱하는 함수를 호출하는 순환호출이 일어나게 되어 한번 순환호출이 일어날때마다 문제의 크기가 1씩 작아지게 됩니다.

20-(2). 하노이의 탑 문제에서는 n개의 원판을 옮기는 문제가 다음 호출에서 n-1개의 원판을 중간 기둥에 옮기는 문제 + n번째 원판을 마지막 기둥으로 옮기기 + n-1개의 원판을 중간 기둥에서 최종 기둥으로 옮기는 문제로 작아지게 됩니다.

21. hint부분에 있는 순환 호출 부분에 flood_fill 함수의 인자를 상하좌우로 넣으면(

예시: 
```
flood_fill(x + 1, y);

flood_fill(x - 1, y);

flood_fill(x, y + 1);

flood_fill(x, y - 1);
```
)

한 방향으로 가면서 색을 검정색으로 채우다가 더 이상 채울 곳이 없으면 가장 최근에 부른 함수들 중에서 채울 곳이 있는 방향을 먼저 채우는 식으로 진행하며 결국 모든 흰색을 검정색으로 채우게 됩니다.

전체 코드 예시:
```
#include <stdio.h>

#define WHITE 0

#define BLACK 1

#define YELLOW 2

int screen[30][30];

char read_pixel(int x, int y) {

return screen[x][y];

}

void write_pixel(int x, int y,int color) {

screen[x][y] = color;

}

void flood_fill(int x, int y) {

​

if (read_pixel(x, y) == WHITE) {

write_pixel(x, y, BLACK);

for (int i = 0; i < 10; i++) {

for (int j = 0; j < 10; j++) {

printf("%d", screen[i][j]);

}

printf("\n");

}

printf("\n");

flood_fill(x + 1, y);

flood_fill(x - 1, y);

flood_fill(x, y + 1);

flood_fill(x, y - 1);

}

}

int main(){

for (int i = 0; i < 10; i++) {

screen[0][i] = 2;

screen[9][i] = 2;

screen[i][0] = 2;

screen[i][9] = 2;

}

screen[1][2] = 2;

screen[1][4] = 2;

screen[1][5] = 2;

screen[1][7] = 2;

screen[2][4] = 2;

screen[2][7] = 2;

screen[3][1] = 2;

screen[5][1] = 2;

screen[5][8] = 2;

screen[6][1] = 2;

screen[6][2] = 2;

screen[6][7] = 2;

screen[6][8] = 2;

screen[7][5] = 2;

screen[8][1] = 2;

screen[8][2] = 2;

screen[8][3] = 2;

screen[8][5] = 2;

screen[8][7] = 2;

screen[8][8] = 2;

​

flood_fill(3, 3);

}
```
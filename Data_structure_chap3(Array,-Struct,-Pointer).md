책을 안 읽고 문제만 푸신 분들도 있는 것 같아 최대한 모든 내용을 이해한 후 풀어보고 다른 분들의 답들도 확인해 본 뒤 이 글을 적습니다.

물론 제 풀이도 오답이 당연히 있을 것이고, 오답에 대한 피드백은 적극적으로 수용하겠습니다.

읽어주셔서 감사합니다.   
**PS: 제가 마크다운 문법을 잘 몰라 메모장에 쓰던대로 적다보니 {} 사이의 코드들이 따로 적힌 것 같이 표시되는 현상이 발생했습니다. 양해 부탁드립니다.** 
# 연습문제 정답
1.

4 * 10 * 20 = 800 이므로 800바이트입니다.

2.

1번 문제처럼 float 자료형의 크기는 4바이트이므로 1000+ 4*10을 하면 1040바이트가 나오게 됩니다.

3.

2번

4.

코드 예시:
```
#include <stdio.h>

int two[10];

int main(){

  for(int i = 0; i < 10; i++{

    two[i] = 1;

    for(int j = 0; j < i; j++{

      two[i] *= 2;

    }

  }

  for(int i = 0; i < 10; i++){

    printf("%d\n", two[i]);

  }

  return 0;

}
```
pow()를 사용하여 더 간단하게 만드셔도 됩니다.

5.

코드예시:
```
struct person{

  char name[10];

  int age;

  float salary;

};
```
6.

코드예시:
```
#include <stdio.h>

​

typedef struct complexTag{

  float real;

  float imaginary;

}complex;

int main{

  complex c1 = { 12.12, 12.34 };

  complex c2 = { 12.34, 12.12 };

  printf("%f, %f\n", c1.real, c2.imaginary);

  return 0;

}
```
7.

코드예시:
```
#include <stdio.h>

​

typedef struct complexTag{

  float real;

  float imaginary;

}complex;

complex complex_add(complex a, complex b){

  complex c;

  c.real = a.real + b.real;

  c.imaginary = a.imaginary + b.imaginary;

}

int main{

  complex c1 = { 12.12, 12.34 };

  complex c2 = { 12.34, 12.12 };

  complex c3 = complex_add(c1, c2);

  printf("%f, %f\n", c3.real, c3.imaginary);

  return 0;

}
```
8.

예시코드:
```
#include <stdio.h>

​

int array[50];

int items = 0;

void insert(int arr[], int loc, int value){

  if (loc < items){

    for(int i = items; i > loc; i--){

      arr[i] = arr[i - 1];

    }

  }

  items++;

  arr[loc] = value;

}

int main(){

  for(int i = 0; i <10; i++){

    array[i] = i;

    items++;

  }

  for(int i =0; i <10; i++){

    printf("%d", array[i]);

  }

  printf("\n");

  insert(array, 2, 7);

  for(int i = 0; i <= 10; i++){

    printf("%d", array[i]);

  }

  return 0;

}
```
9.

한번 정수가 삽입될 때마다 items - loc개의 정수가 뒤로 밀려야 하므로 데이터의 개수에 비례한 O(n)의 시간복잡도를 가지게 됩니다.

10.

예시코드:
```
#include <stdio.h>

​

int array[50];

int items = 0;

void delete1(int arr[], int loc){

  for(int i = loc; i < items - 1; i++){

    arr[i] = arr[i +1];

  }

  items--;

  arr[items] = NULL;

}

int main(){

  for(int i = 0; i <10; i++){

    array[i] = i;

    items++;

  }

  for(int i =0; i <10; i++){

    printf("%d", array[i]);

  }

  printf("\n");

  delete1(array, 2);

  for(int i = 0; i < 9; i++){

    printf("%d", array[i]);

  }

  return 0;

}
```
delete는 이미 예약어로 지정되어 있는 것 같아 함수 이름을 delete1으로 바꾸었습니다.

11.

한번 정수를 삭제할 때마다 items - loc개의 정수가 앞으로 이동해야 하므로 O(n)의 시간복잡도를 가지게 됩니다.

12.

예시코드:
```
#include <stdio.h>

#include <stdlib.h>

#include <string.h>

​

typedef struct testTag{

  int value;

  char str[20];

}test;

int main(){

  test *p = (test *)malloc(sizeof(test));

  if(p == NULL){

    fprintf(stderr,"error!");

    exit(1);

  }

  p->value = 100;

  strcpy_s(p->str,sizeof(p->str), "just testing");

  printf("%d, %s\n", p->value, p->str);

  free(p);

  return 0;

}
```
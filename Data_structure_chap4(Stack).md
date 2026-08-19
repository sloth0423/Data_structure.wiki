책을 안 읽고 문제만 푸신 분들도 있는 것 같아 최대한 모든 내용을 이해한 후 풀어보고 다른 분들의 답들도 확인해 본 뒤 이 글을 적습니다.

물론 제 풀이도 오답이 당연히 있을 것이고, 오답에 대한 피드백은 적극적으로 수용하겠습니다.   

연습 문제를 풀기 전 공부했던 코드를 재사용해가며 문제를 풀어 예시 코드에 불필요한 코드들이 들어가 있는 점 양해 부탁드립니다.

읽어주셔서 감사합니다.   
# 연습문제 정답

1.   
스택에 삽입 작업을 하게 되면 스택에 요소가 쌓이게 되기 때문에 스택에 쌓여있는 요소들 중 마지막 요소의 인덱스를 뜻하는 top의 값이 하나 오르게 됩니다.   
답: (4)   

2.   
스택은 후입선출(LIFO)의 구조를 가지기 때문에 마지막으로 들어간 요소가 제일 처음 나오게 됩니다.   
답: (2)      

3.   
2번에서 상술한 바와 같이 후입선출의 구조를 가지기 때문에 마지막에 들어간 세 요소 50, 40, 30이 삭제 되게 됩니다.   
답: 2개     

4.   
1번에서 상술한 바와 같이 top의 값은 스택에 쌓여있는 요소들 중 마지막 요소의 인덱스를 뜻하기 때문에 스택에 저장된 요소들은 총 4개가 됩니다.   
답: 4개   

5.   
먼저 배열로 구현된 스택에서 공백 상태는 top == 0이 아닙니다. top == 0은 요소가 하나 들어있다는 뜻이기 때문에 공백상태는 top == -1로 표현하게 됩니다.   
다음으로 포화상태에 해당되는 조건은 top == (MAX_STACK_SIZE - 1)인데 이유는 1번에서 상술한 바와 같습니다. (인덱스가 0부터 시작하기 때문입니다.)   
답: 1번(공백상태), 3번(포화상태)   

6.   
스택에 항목들을 삽입하고 삭제하는 연산은 이미 스택에 들어있는 데이터의 수와 관계없이 무조건 O(1)의 시간복잡도를 가지게 됩니다.(데이터가 들어오고 나오는 부분이 한 곳이고 해당 부분이 나머지 다른 데이터들과 상관 없는 부분이기 때문입니다.)   
답:(1)   

7.   
순서대로 A가 스택에 쌓임->B가 스택에 쌓임->E가 스택에 쌓임->B와 E가 스택에서 나가고 B + E가 스택에 쌓임->...순서대로 되기 때문에 가장 먼저 수행되는 연산은 B + E가 됩니다.   
답:(1)   

8.   
이미지 참조   
<img width="600" height="450" alt="20260807_191933" src="https://github.com/user-attachments/assets/1c517904-01e9-4d78-8c14-f0e1e6fb42cb" />   

9.   
이미지 참조   
<img width="600" height="450" alt="20260807_193331" src="https://github.com/user-attachments/assets/11ee7a14-cebf-4f94-a35d-6e19509f24cd" />   

10.   
책에서 계속 사용하던 코드를 사용하여 만들어 보았습니다.   
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#define MAX_STACK_SIZE 100
#define MAZE_SIZE 10

typedef int element;
typedef struct StackTypeTag {
	element* data;
	int capacity;
	int top;
}StackType;

void init_stack(StackType* s) {
	s->top = -1;
	printf("정수 배열의 크기: ");
	scanf_s("%d", &(s->capacity));
	s->data = (element*)malloc(s->capacity * sizeof(element));
	if (s->data == NULL) {
		fprintf(stderr, "error!\n");
		exit(1);
	}
}
void delete1(StackType* s) {
	free(s->data);
}
int is_empty(StackType* s) {
	return (s->top == -1);
}
int is_full(StackType* s) {
	return (s->top == (s->capacity) - 1);
}
void push(StackType* s, element item) {
	if (is_full(s)) {
		s->capacity *= 2;
		element* temp = (element*)realloc(s->data, s->capacity * sizeof(element));
		if (temp == NULL) {
			fprintf(stderr, "error!");
			delete1(s);
			exit(1);
		}
		s->data = temp;
	}
	s->data[++(s->top)] = item;
}
element pop(StackType* s) {
	if (is_empty(s)) {
		fprintf(stderr, "error!");
		delete1(s);
		exit(1);
	}
	return s->data[(s->top)--];
}
element peek(StackType* s) {
	if (is_empty(s)) {
		fprintf(stderr, "error!");
		delete1(s);
		exit(1);
	}
	return s->data[s->top];
}
void scan_push(StackType *s) {
	int n;
	printf("정수를 입력하시오: ");
	while(!is_full(s)){
		scanf_s("%d", &n);
		push(s, n);
	}
}
void print_stack(StackType* s) {
	printf("반전된 정수 배열: ");
	while (!is_empty(s)) {
		printf("%d ", pop(s));
	}
}
int main() {
	StackType s;
	init_stack(&s);
	scan_push(&s);
	print_stack(&s);
	delete1(&s);
	return 0;
}
```   

11.   
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#define MAX_STACK_SIZE 100
#define MAZE_SIZE 10

typedef int element;
typedef struct StackTypeTag {
	element* data;
	int capacity;
	int top;
}StackType;

void init_stack(StackType* s) {
	s->top = -1;
	s->capacity = 1;
	s->data = (element*)malloc(s->capacity * sizeof(element));
	if (s->data == NULL) {
		fprintf(stderr, "error!\n");
		exit(1);
	}
}
void delete1(StackType* s) {
	free(s->data);
}
int is_empty(StackType* s) {
	return (s->top == -1);
}
int is_full(StackType* s) {
	return (s->top == (s->capacity) - 1);
}
void push(StackType* s, element item) {
	if (is_full(s)) {
		s->capacity *= 2;
		element* temp = (element*)realloc(s->data, s->capacity * sizeof(element));
		if (temp == NULL) {
			fprintf(stderr, "error!");
			delete1(s);
			exit(1);
		}
		s->data = temp;
	}
	s->data[++(s->top)] = item;
}
element pop(StackType* s) {
	if (is_empty(s)) {
		fprintf(stderr, "error!");
		delete1(s);
		exit(1);
	}
	return s->data[(s->top)--];
}
element peek(StackType* s) {
	if (is_empty(s)) {
		fprintf(stderr, "error!");
		delete1(s);
		exit(1);
	}
	return s->data[s->top];
}
void check_matching(const char* exp) {
	StackType s;
	init_stack(&s);
	int num = 1;
	size_t len = strlen(exp);
	for (int i = 0; i < len; i++) {
		switch (exp[i]) {
		case '(': 
			printf("%d ", num);
			push(&s, num++);
			break;
		case ')':
			printf("%d ", pop(&s));
			break;
		}
	}
	delete1(&s);
}

int main() {
	const char* str = "((())(()))";
	check_matching(str);
	return 0;
}
```   

12.   
문자열의 마지막이 '\0'이라는 것을 이용하여 마지막에 스택에 남아있는 문자들도 출력이 되게 하기 위해 for문의 종료조건을 i <= len으로 설정해주었습니다.(무슨 알파벳이 오더라도  '\0'과는 다른 것을 이용하였습니다.)
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#define MAX_STACK_SIZE 100

typedef char element;
typedef struct StackTypeTag {
	element* data;
	int capacity;
	int top;
}StackType;

void init_stack(StackType* s) {
	s->top = -1;
	s->capacity = 1;
	s->data = (element*)malloc(s->capacity * sizeof(element));
	if (s->data == NULL) {
		fprintf(stderr, "error!\n");
		exit(1);
	}
}
void delete1(StackType* s) {
	free(s->data);
}
int is_empty(StackType* s) {
	return (s->top == -1);
}
int is_full(StackType* s) {
	return (s->top == (s->capacity) - 1);
}
void push(StackType* s, element item) {
	if (is_full(s)) {
		s->capacity *= 2;
		element* temp = (element*)realloc(s->data, s->capacity * sizeof(element));
		if (temp == NULL) {
			fprintf(stderr, "error!");
			delete1(s);
			exit(1);
		}
		s->data = temp;
	}
	s->data[++(s->top)] = item;
}
element pop(StackType* s) {
	if (is_empty(s)) {
		fprintf(stderr, "error!");
		delete1(s);
		exit(1);
	}
	return s->data[(s->top)--];
}
element peek(StackType* s) {
	if (is_empty(s)) {
		fprintf(stderr, "error!");
		delete1(s);
		exit(1);
	}
	return s->data[s->top];
}
void run_length_comp(const char* prev) {
	StackType s;
	init_stack(&s);
	size_t len = strlen(prev);
	int num = 0;
	printf("압축된 문자열: ");
	for (int i = 0; i <= len; i++) {
		char ch = prev[i];
		char ch2 = '\0';
		if ('A' <= ch && ch <= 'Z') ch += 32;
		if (is_empty(&s)||ch == peek(&s)) {
			push(&s, ch);
		}
		else {
			while (!is_empty(&s)) {
				ch2 = pop(&s);
				num++;
			}
			printf("%d%c", num, ch2);
			num = 0;
			push(&s, ch);
		}	
	}
	delete1(&s);
}

int main() {
	char *str = (char *)malloc(MAX_STACK_SIZE*sizeof(char));
	printf("문자열을 입력하시오: ");
	scanf_s("%s",str, MAX_STACK_SIZE);
	printf("\n");
	run_length_comp(str);
	free(str);
	return 0;
}
```   

13.      
12번의 코드를 잘 사용하면 빠르게 풀 수 있을 것 같아 꼼수를 부렸습니다. 프로그램 실행 시 정수를 입력 받아 정수를 출력하는 것 같아 보이지만 사실 문자열(정수처럼 보이는)을 받아 문자열(정수처럼 보이는)을 출력하도록 했습니다. 
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#define MAX_STACK_SIZE 100

typedef char element;
typedef struct StackTypeTag {
	element* data;
	int capacity;
	int top;
}StackType;

void init_stack(StackType* s) {
	s->top = -1;
	s->capacity = 1;
	s->data = (element*)malloc(s->capacity * sizeof(element));
	if (s->data == NULL) {
		fprintf(stderr, "error!\n");
		exit(1);
	}
}
void delete1(StackType* s) {
	free(s->data);
}
int is_empty(StackType* s) {
	return (s->top == -1);
}
int is_full(StackType* s) {
	return (s->top == (s->capacity) - 1);
}
void push(StackType* s, element item) {
	if (is_full(s)) {
		s->capacity *= 2;
		element* temp = (element*)realloc(s->data, s->capacity * sizeof(element));
		if (temp == NULL) {
			fprintf(stderr, "error!");
			delete1(s);
			exit(1);
		}
		s->data = temp;
	}
	s->data[++(s->top)] = item;
}
element pop(StackType* s) {
	if (is_empty(s)) {
		fprintf(stderr, "error!");
		delete1(s);
		exit(1);
	}
	return s->data[(s->top)--];
}
element peek(StackType* s) {
	if (is_empty(s)) {
		fprintf(stderr, "error!");
		delete1(s);
		exit(1);
	}
	return s->data[s->top];
}
void comp(const char* prev) {
	StackType s;
	init_stack(&s);
	size_t len = strlen(prev);
	int num = 0;
	printf("출력: ");
	for (int i = 0; i <= len; i++) {
		char ch = prev[i];
		char ch2 = '\0';
		if (is_empty(&s)||ch == peek(&s)) {
			push(&s, ch);
		}
		else {
			while (!is_empty(&s)) {
				ch2 = pop(&s);
			}
			printf("%c",ch2);
			push(&s, ch);
		}	
	}
	delete1(&s);
}

int main() {
	char *str = (char *)malloc(MAX_STACK_SIZE*sizeof(char));
	printf("정수를 입력하시오: ");
	scanf_s("%s",str, MAX_STACK_SIZE);
	printf("\n");
	comp(str);
	free(str);
	return 0;
}
```

14.   
일반적인 코드   
```c
int get_size(StackType* s) {
	int count = 0;
	while (!is_empty(s)) {
		pop(s);
		count++;
	}
	return count;
}
```
top변수를 만들어 놨을 때의 코드   
```c
int size(StackType *s){
    return s->top + 1;
}
```   

15.   
경로를 담을 배열을 하나 만들어서 그곳에 경로를 저장하게 했습니다. 하지만 막다른 길을 만났을 때 스택에 저장해 놓은 좌표(이동할 수 있는 갈림길의 좌표)로 돌아가는 과정의 경로는 표시되지 않습니다.   
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#define MAX_STACK_SIZE 100
#define MAZE_SIZE 10

typedef struct elementTag {
	short r;
	short c;
}element;

typedef struct StackTypeTag {
	element* data;
	int capacity;
	int top;
}StackType;

void init_stack(StackType* s) {
	s->top = -1;
	s->capacity = 1;
	s->data = (element*)malloc(s->capacity * sizeof(element));
	if (s->data == NULL) {
		fprintf(stderr, "error!\n");
		exit(1);
	}
}
void delete1(StackType* s) {
	free(s->data);
}
int is_empty(StackType* s) {
	return (s->top == -1);
}
int is_full(StackType* s) {
	return (s->top == (s->capacity) - 1);
}
void push(StackType* s, element item) {
	if (is_full(s)) {
		s->capacity *= 2;
		element* temp = (element*)realloc(s->data, s->capacity * sizeof(element));
		if (temp == NULL) {
			fprintf(stderr, "error!");
			delete1(s);
			exit(1);
		}
		s->data = temp;
	}
	s->data[++(s->top)] = item;
}
element pop(StackType* s) {
	if (is_empty(s)) {
		fprintf(stderr, "error!");
		delete1(s);
		exit(1);
	}
	return s->data[(s->top)--];
}
element peek(StackType* s) {
	if (is_empty(s)) {
		fprintf(stderr, "error!");
		delete1(s);
		exit(1);
	}
	return s->data[s->top];
}

element here = { 1,0 }, entry = { 1,0 };

char maze[MAZE_SIZE][MAZE_SIZE] = {
	{'1','1','1','1','1','1','1','1','1','1'},
	{'e','0','0','0','1','0','0','0','0','1'},
	{'1','0','0','0','1','0','0','0','0','1'},
	{'1','0','1','1','1','0','0','1','0','1'},
	{'1','0','0','0','1','0','0','1','0','1'},
	{'1','0','1','0','1','0','0','1','0','1'},
	{'1','0','1','0','1','0','0','1','0','1'},
	{'1','0','1','0','1','0','0','1','0','1'},
	{'1','0','1','0','0','0','0','1','0','x'},
	{'1','1','1','1','1','1','1','1','1','1'}
};
void push_loc(StackType* s, int r, int c) {
	if (r < 0 || c < 0 || r >= MAZE_SIZE || c >= MAZE_SIZE) return;
	if (maze[r][c] != '1' && maze[r][c] != '.') {
		element tmp;
		tmp.r = r;
		tmp.c = c;
		push(s, tmp);
	}
}
void maze_print(char maze[MAZE_SIZE][MAZE_SIZE]) {
	printf("\n");
	for (int r = 0; r < MAZE_SIZE; r++) {
		for (int c = 0; c < MAZE_SIZE; c++) {
			printf("%c", maze[r][c]);
		}
		printf("\n");
	}
}

int main() {
	int r, c;
	StackType s;
	init_stack(&s);
	int count = 0;
	element route[MAZE_SIZE * MAZE_SIZE] = {0};
	here = entry;
	while (maze[here.r][here.c] != 'x') {
		r = here.r;
		c = here.c;
		maze[r][c] = '.';
		route[count++] = here;
		maze_print(maze);
		push_loc(&s, r - 1, c);
		push_loc(&s, r + 1, c);
		push_loc(&s, r, c - 1);
		push_loc(&s, r, c + 1);
		if (is_empty(&s)) {
			printf("실패\n");
			delete1(&s);
			return 1;
		}
		else {
			here = pop(&s);
		}
	}
	printf("\n");
	for (int i = 0; i < count; i++) {
		printf("{%d, %d} ->", route[i].r, route[i].c);
	}
	printf("{%d, %d}\n", here.r, here.c);
	printf("성공\n");
	delete1(&s);
	return 0;
}
```

16.   
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#define MAX_STACK_SIZE 100

typedef char element;
typedef struct StackTypeTag {
	element* data;
	int capacity;
	int top;
}StackType;

void init_stack(StackType* s) {
	s->top = -1;
	s->capacity = 1;
	s->data = (element*)malloc(s->capacity * sizeof(element));
	if (s->data == NULL) {
		fprintf(stderr, "error!\n");
		exit(1);
	}
}
void delete1(StackType* s) {
	free(s->data);
}
int is_empty(StackType* s) {
	return (s->top == -1);
}
int is_full(StackType* s) {
	return (s->top == (s->capacity) - 1);
}
void push(StackType* s, element item) {
	if (is_full(s)) {
		s->capacity *= 2;
		element* temp = (element*)realloc(s->data, s->capacity * sizeof(element));
		if (temp == NULL) {
			fprintf(stderr, "error!");
			delete1(s);
			exit(1);
		}
		s->data = temp;
	}
	s->data[++(s->top)] = item;
}
element pop(StackType* s) {
	if (is_empty(s)) {
		fprintf(stderr, "error!");
		delete1(s);
		exit(1);
	}
	return s->data[(s->top)--];
}
element peek(StackType* s) {
	if (is_empty(s)) {
		fprintf(stderr, "error!");
		delete1(s);
		exit(1);
	}
	return s->data[s->top];
}
void palindrome_check(const char* str) {
	StackType s;
	init_stack(&s);
	size_t len = strlen(str);
	char *string = (char *)malloc((len + 1) * sizeof(char));
	if (string == NULL) {
		fprintf(stderr, "error!");
		exit(1);
	}
	char ch;
	int count = 0;
	for (int i = 0; i < len; i++) {
		ch = str[i];
		if (ch == '.' || ch == '\'' || ch == '"' || ch == ' '|| ch == ',' || ch == '\n') continue;
		if (ch >= 'A' && ch <= 'Z') ch += 32;
		string[count++] = ch;
	}
	for (int i = 0; i < count; i++) {
		push(&s, string[i]);
	}
	for (int i = 0; i < count; i++) {
		if (string[i] != pop(&s)) {
			printf("회문이 아닙니다.");
			free(string);
			delete1(&s);
			return;
		}
	}
	printf("회문입니다.");
	free(string);
	delete1(&s);
}
int main() {
	char input[MAX_STACK_SIZE];
	printf("문자열을 입력하시오: ");
	if (fgets(input, sizeof(input), stdin) != NULL) {
		palindrome_check(input);
	}
	return 0;
}
```
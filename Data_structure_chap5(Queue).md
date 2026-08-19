책을 안 읽고 문제만 푸신 분들도 있는 것 같아 최대한 모든 내용을 이해한 후 풀어보고 다른 분들의 답들도 확인해 본 뒤 이 글을 적습니다.

물론 제 풀이도 오답이 당연히 있을 것이고, 오답에 대한 피드백은 적극적으로 수용하겠습니다.   

연습 문제를 풀기 전 공부했던 코드를 재사용해가며 문제를 풀어 예시 코드에 불필요한 코드들이 들어가 있는 점 양해 부탁드립니다.

읽어주셔서 감사합니다.   
# 연습문제 정답

1.   
큐는 입력한 순서대로 출력이 되는 선입선출(FIFO)의 구조를 가지고 있기 때문에 A, B, C, D, E 순서대로 출력이 됩니다.   
답:(a)   

2.   
원형큐의 front가 rear보다 작은 경우에는 rear에서 front를 빼주면 요소의 개수가 나오게 됩니다. 다만 front가 rear보다 큰 경우에는 rear에 MAX_QUEUE_SIZE를 더해준 뒤 front를 빼주셔야 요소의 개수가 나오게 됩니다.    
답:(b)   

3.   
큐의 dequeue연산은 큐의 앞에 위치한 요소를 삭제하는 연산이기 때문에 40, 50이 큐에 남게 됩니다.   
답:40, 50   

4.   
원형 큐에서 공백 상태에 해당하는 조건은 front와 rear의 값이 같을 때입니다. (원형 큐의 모든 공간에 요소를 넣을 경우에도 front와 rear의 값이 같아지기 때문에 원형 큐에는 모든 공간에 요소를 넣지 않습니다. 따라서 포화 상태에 해당하는 조건은 (rear + 1) % MAX_QUEUE_SIZE == front일 때입니다.)   
답:(c)   

5.   
큐의 enqueue연산은 큐의 rear값 만을 증가시킵니다.   
답:(2)   

6.   
이미지 참조   
<img width="450" height="600" alt="20260811_205541" src="https://github.com/user-attachments/assets/eb2c287c-b346-4d0e-9d9a-29c34757a9c3" />   

7.   
큐의 enqueue연산과 dequeue연산은 큐에 데이터가 몇 개 들어있는지와 상관없이 항상 똑같은 시간이 걸립니다. 따라서 O(1)의 시간복잡도를 가지게 됩니다.   
답:(1)   

8.   
예시 코드:   
```c
#include <stdio.h>
#include <stdlib.h>
#define MAX_QUEUE_SIZE 5

typedef int element;

typedef struct QueueTypeTag {
	int front;
	int rear;
	element data[MAX_QUEUE_SIZE];
}QueueType;
void error(const char* message) {
	fprintf(stderr, "%s\n", message);
	exit(1);
}
void init_queue(QueueType* q) {
	q->front = 0;
	q->rear = 0;
}
int is_empty(QueueType* q) {
	return (q->front == q->rear);
}
int is_full(QueueType* q) {
	return ((q->rear + 1) % MAX_QUEUE_SIZE == q->front);
}
void enqueue(QueueType* q, element item) {
	if (is_full(q)) {
		error("큐가 포화상태입니다.");
		return;
	}
	q->rear = (q->rear + 1) % MAX_QUEUE_SIZE;
	q->data[q->rear] = item;
}
element dequeue(QueueType* q) {
	if (is_empty(q)) {
		error("큐가 공백상태입니다.");
		return -1;
	}
	q->front = (q->front + 1) % MAX_QUEUE_SIZE;
	element item = q->data[q->front];
	return item;
}
element peek(QueueType* q) {
	if (is_empty(q)) {
		error("큐가 공백상태입니다.");
		return -1;
	}
	element item = q->data[(q->front + 1) % MAX_QUEUE_SIZE];
	return item;
}
void print_queue(QueueType* q) {
	printf("front=%d rear=%d = ", q->front, q->rear);
	if (!is_empty(q)) {
		int i = q->front;
		do {
			i = (i + 1) % MAX_QUEUE_SIZE;
			printf("%d | ", q->data[i]);
			if (i == q->rear)
				break;
		} while (i != q->front);
	}
	printf("\n");
}
int get_count(QueueType* q) {
	if (q->front > q->rear) {
		return MAX_QUEUE_SIZE + q->rear - q->front;
	}
	return q->rear - q->front;
}

int main() {
	int item;
	QueueType q;

	init_queue(&q);

	printf("%d\n",get_count(&q));
	enqueue(&q, 1);
	printf("%d\n",get_count(&q));
	return 0;
}
``` 
9.   
예시 코드:   
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#define MAX_STACK_SIZE 100
#define MAZE_SIZE 10

typedef struct elementTag {
	char ch;
	int num;
}element;
typedef struct StackTypeTag {
	element* data;
	int capacity;
	int top;
}StackType;

typedef struct QueueTypeTag {
	StackType s1;
	StackType s2;
}QueueType;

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
void enqueue(QueueType* q, element item) {
	push(&(q->s1), item);
}
element dequeue(QueueType* q) {
	if (is_empty(&(q->s2))){
		while (!is_empty(&(q->s1))) {
			push(&(q->s2), pop(&(q->s1)));
		}
	}
	if (is_empty(&(q->s2))) {
		fprintf(stderr, "error!");
		exit(1);
	}
	return pop(&(q->s2));
}

int main(){
	QueueType q;
	
	init_stack(&q.s1);
	init_stack(&q.s2);

	element e1 = { '1', 1 };
	enqueue(&q, e1);
	element e2 = { '2', 2 };
	enqueue(&q, e2);
	element e3 = dequeue(&q);
	printf("%c, %d\n", e3.ch, e3.num);
	element e4 = dequeue(&q);
	printf("%c, %d\n", e4.ch, e4.num);
	delete1(&q.s1);
	delete1(&q.s2);
	return 0;
}

```   
10.   
예시 코드:   
```c
#include <stdio.h>
#include <stdlib.h>
#define MAX_QUEUE_SIZE 5

typedef int element;

typedef struct QueueTypeTag {
	int front;
	int rear;
	element data[MAX_QUEUE_SIZE];
}QueueType;
void error(const char* message) {
	fprintf(stderr, "%s\n", message);
	exit(1);
}
void init_queue(QueueType* q) {
	q->front = 0;
	q->rear = 0;
}
int is_empty(QueueType* q) {
	return (q->front == q->rear);
}
int is_full(QueueType* q) {
	return ((q->rear + 1) % MAX_QUEUE_SIZE == q->front);
}
void enqueue(QueueType* q, element item) {
	if (is_full(q)) {
		error("큐가 포화상태입니다.");
		return;
	}
	q->rear = (q->rear + 1) % MAX_QUEUE_SIZE;
	q->data[q->rear] = item;
}
element dequeue(QueueType* q) {
	if (is_empty(q)) {
		error("큐가 공백상태입니다.");
		return -1;
	}
	q->front = (q->front + 1) % MAX_QUEUE_SIZE;
	element item = q->data[q->front];
	return item;
}
element peek(QueueType* q) {
	if (is_empty(q)) {
		error("큐가 공백상태입니다.");
		return -1;
	}
	element item = q->data[(q->front + 1) % MAX_QUEUE_SIZE];
	return item;
}
void print_queue(QueueType* q) {
	printf("front=%d rear=%d = ", q->front, q->rear);
	if (!is_empty(q)) {
		int i = q->front;
		do {
			i = (i + 1) % MAX_QUEUE_SIZE;
			printf("%d | ", q->data[i]);
			if (i == q->rear)
				break;
		} while (i != q->front);
	}
	printf("\n");
}
element fib(int arg) {
	QueueType q;
	init_queue(&q);

	enqueue(&q, 0);
	enqueue(&q, 1);
	if (arg == 0) return 0;
	if (arg == 1) return 1;
	int var1, var2, rslt= 0;
	for (int i = 1; i < arg; i++) {
		var1 = dequeue(&q);
		var2 = peek(&q);
		rslt = var1 + var2;
		enqueue(&q, rslt);
	}
	return rslt;
}

int main() {
	printf("%d\n", fib(3));
	printf("%d\n", fib(4));

	return 0;
}
```
11.   
예시 코드:   
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#define MAX_DEQUE_SIZE 100

typedef char element;
typedef struct DequeTypeTag {
	int front;
	int rear;
	element data[MAX_DEQUE_SIZE];
}DequeType;

void error(const char* message) {
	fprintf(stderr, "%s\n", message);
	exit(1);
}
void init_deque(DequeType* q) {
	q->front = 0;
	q->rear = 0;
}
int is_empty(DequeType* q) {
	return (q->front == q->rear);
}
int is_full(DequeType* q) {
	return ((q->rear + 1) % MAX_DEQUE_SIZE == q->front);
}
void add_front(DequeType* q, element item) {
	if (is_full(q)) {
		error("덱이 포화상태입니다.");
		return;
	}
	q->data[q->front] = item;
	q->front = (q->front - 1 + MAX_DEQUE_SIZE) % MAX_DEQUE_SIZE; 
	// 음수가 되면 %연산이 안되기 때문에 MAX_DEQUE_SIZE를 더해준다.
}
void add_rear(DequeType* q, element item) {
	if (is_full(q)) {
		error("덱이 포화상태입니다.");
		return;
	}
	q->rear = (q->rear + 1) % MAX_DEQUE_SIZE;
	q->data[q->rear] = item;
}
element delete_front(DequeType* q) {
	if (is_empty(q)) {
		error("덱이 공백상태입니다.");
		return -1;
	}
	q->front = (q->front + 1) % MAX_DEQUE_SIZE;
	element item = q->data[q->front];
	return item;
}
element delete_rear(DequeType* q) {
	if (is_empty(q)) {
		error("덱이 공백상태입니다.");
		return -1;
	}
	element item = q->data[q->rear];
	q->rear = (q->rear - 1 + MAX_DEQUE_SIZE) % MAX_DEQUE_SIZE;
	// 음수가 되면 %연산이 안되기 때문에 MAX_DEQUE_SIZE를 더해준다.
	return item;
}
element get_front(DequeType* q) {
	if (is_empty(q)) {
		error("덱이 공백상태입니다.");
		return -1;
	}
	element item = q->data[(q->front + 1) % MAX_DEQUE_SIZE];
	return item;
}
element get_rear(DequeType* q) {
	if (is_empty(q)) {
		error("덱이 공백상태입니다.");
		return -1;
	}
	element item = q->data[q->rear];
	return item;
}
void check_palindrome(const char* str) {
	DequeType d;
	init_deque(&d);
	int len = strlen(str);
	char ch, ch_front, ch_rear;
	for (int i = 0; i < len; i++) {
		ch = str[i];
			if (ch != '\0' && ch != ' ' && ch != '.' && ch != '\'' && ch != '"' && ch != ',') {
				if (ch >= 'A' && ch <= 'Z') ch += 32;
				add_rear(&d, ch);
			}
	}
	while(!is_empty(&d)) {
		ch_front = delete_front(&d);
		if (is_empty(&d)) break;
		ch_rear = delete_rear(&d);
		if (ch_front != ch_rear) {
			printf("회문이 아닙니다.\n");
			return;
		}
	}
	printf("회문입니다.\n");
}
void print_deque(DequeType* q) {
	printf("front=%d rear=%d = ", q->front, q->rear);
	if (!is_empty(q)) {
		int i = q->front;
		do {
			i = (i + 1) % MAX_DEQUE_SIZE;
			printf("%c | ", q->data[i]);
			if (i == q->rear)
				break;
		} while (i != q->front);
	}
	printf("\n");
}

int main() {
	DequeType d;
	init_deque(&d);
	
	check_palindrome("madam, I'm Adam");
	return 0;
}
```
12.   
예시 코드:   
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
#define MAX_DEQUE_SIZE 20

typedef int element;
typedef struct DequeTypeTag {
	int front;
	int rear;
	element data[MAX_DEQUE_SIZE];
}DequeType;

void error(const char* message) {
	fprintf(stderr, "%s\n", message);
	exit(1);
}
void init_deque(DequeType* q) {
	q->front = 0;
	q->rear = 0;
}
int is_empty(DequeType* q) {
	return (q->front == q->rear);
}
int is_full(DequeType* q) {
	return ((q->rear + 1) % MAX_DEQUE_SIZE == q->front);
}
void add_front(DequeType* q, element item) {
	if (is_full(q)) {
		error("덱이 포화상태입니다.");
		return;
	}
	q->data[q->front] = item;
	q->front = (q->front - 1 + MAX_DEQUE_SIZE) % MAX_DEQUE_SIZE;
	// 음수가 되면 %연산이 안되기 때문에 MAX_DEQUE_SIZE를 더해준다.
}
void add_rear(DequeType* q, element item) {
	if (is_full(q)) {
		error("덱이 포화상태입니다.");
		return;
	}
	q->rear = (q->rear + 1) % MAX_DEQUE_SIZE;
	q->data[q->rear] = item;
}
element delete_front(DequeType* q) {
	if (is_empty(q)) {
		error("덱이 공백상태입니다.");
		return -1;
	}
	q->front = (q->front + 1) % MAX_DEQUE_SIZE;
	element item = q->data[q->front];
	return item;
}
element delete_rear(DequeType* q) {
	if (is_empty(q)) {
		error("덱이 공백상태입니다.");
		return -1;
	}
	element item = q->data[q->rear];
	q->rear = (q->rear - 1 + MAX_DEQUE_SIZE) % MAX_DEQUE_SIZE;
	// 음수가 되면 %연산이 안되기 때문에 MAX_DEQUE_SIZE를 더해준다.
	return item;
}
element get_front(DequeType* q) {
	if (is_empty(q)) {
		error("덱이 공백상태입니다.");
		return -1;
	}
	element item = q->data[(q->front + 1) % MAX_DEQUE_SIZE];
	return item;
}
element get_rear(DequeType* q) {
	if (is_empty(q)) {
		error("덱이 공백상태입니다.");
		return -1;
	}
	element item = q->data[q->rear];
	return item;
}
int get_count(DequeType* d) {
	if (d->front > d->rear) {
		return MAX_DEQUE_SIZE + d->rear - d->front;
	}
	return d->rear - d->front;
}

void print_deque(DequeType* q) {
	printf("front=%d rear=%d = ", q->front, q->rear);
	if (!is_empty(q)) {
		int i = q->front;
		do {
			i = (i + 1) % MAX_DEQUE_SIZE;
			printf("%d | ", q->data[i]);
			if (i == q->rear)
				break;
		} while (i != q->front);
	}
	printf("\n");
}

int main() {
	DequeType d1, d2, d3;
	init_deque(&d1);
	init_deque(&d2);
	init_deque(&d3);
	int simulation_times = 30;
	int clock = 0;
	srand(time(NULL));
	int d1_qty = rand() % 15;
	int d2_qty = rand() % 15;
	int d3_qty = rand() % 15;
	for (int i = 0; i < d1_qty; i++) {
		add_rear(&d1, i);
	}
	for (int i = 0; i < d2_qty; i++) {
		add_rear(&d2, i);
	}
	for (int i = 0; i < d3_qty; i++) {
		add_rear(&d3, i);
	}
	for(; clock < simulation_times; clock++){
		if (is_empty(&d1) && is_empty(&d2) && is_empty(&d3))
			break;
		if (is_empty(&d1)) {
			(get_count(&d2) > get_count(&d3)) ? add_rear(&d1, delete_rear(&d2)):add_rear(&d1, delete_rear(&d3));
		}
		if (is_empty(&d2)) {
			(get_count(&d1) > get_count(&d3)) ? add_rear(&d2, delete_rear(&d1)) : add_rear(&d2, delete_rear(&d3));
		}
		if (is_empty(&d3)) {
			(get_count(&d1) > get_count(&d2)) ? add_rear(&d3, delete_rear(&d1)) : add_rear(&d3, delete_rear(&d2));
		}
		printf("일하기 전");
		print_deque(&d1);
		print_deque(&d2);
		print_deque(&d3);
		printf("\n");
		delete_front(&d1);
		delete_front(&d2);
		delete_front(&d3);
		printf("일한 후");
		print_deque(&d1);
		print_deque(&d2);
		print_deque(&d3);
		printf("\n");
	}

	return 0;
}

```
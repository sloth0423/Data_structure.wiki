책을 안 읽고 문제만 푸신 분들도 있는 것 같아 최대한 모든 내용을 이해한 후 풀어보고 다른 분들의 답들도 확인해 본 뒤 이 글을 적습니다.

물론 제 풀이도 오답이 당연히 있을 것이고, 오답에 대한 피드백은 적극적으로 수용하겠습니다.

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

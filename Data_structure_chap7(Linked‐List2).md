책을 안 읽고 문제만 푸신 분들도 있는 것 같아 최대한 모든 내용을 이해한 후 풀어보고 다른 분들의 답들도 확인해 본 뒤 이 글을 적습니다.

물론 제 풀이도 오답이 당연히 있을 것이고, 오답에 대한 피드백은 적극적으로 수용하겠습니다.   

연습 문제를 풀기 전 공부했던 코드를 재사용해가며 문제를 풀어 예시 코드에 불필요한 코드들이 들어가 있는 점 양해 부탁드립니다.

읽어주셔서 감사합니다.   
# 연습문제 정답   

1.   
스택은 LIFO(후입선출)의 구조를 가지고 있으므로 데이터의 입출력이 한 쪽(top)에서만 일어나게 됩니다. 따라서 보기 1번은 맞습니다.   
보기 1번에 의해 가장 최근에 입력된 자료는 top이 가리키고 있으므로 top에서 가장 먼 d가 스택에 추가한지 가장 오래된 자료가 맞습니다. 따라서 보기 2번은 맞습니다.   
스택의 pop연산은 top에 위치한 자료를 가져오는 것으로 (ㄴ)에서 c는 top에서 3번째에 위치하므로 pop 연산이 3회 필요합니다. 따라서 보기 3번이 틀렸습니다.   
보기 2번에서 상술한 바와 같이 스택에 추가한지 오래된 자료일수록 top과 멀기 때문에 (ㄱ)에서 스택에 추가된 순서는 d,c,b가 맞습니다. 따라서 보기 4번은 맞습니다.   
답:(3)   
2.   
문제의 자료구조들((1)배열로 구현된 리스트, (2) 단순 연결 리스트, (3) 원형 연결 리스트, (4) 이중 연결 리스트) 중 삽입과 삭제 작업이 자주 발생할 때 실행 시간이 가장 많이 소요되는 자료구조는 배열로 구현된 리스트로, 배열은 배열의 처음과 중간에 요소를 삽입할 경우 삽입할 공간의 뒷 요소들을 뒤로 한 칸씩 미는 작업, 처음과 중간 요소를 삭제할 경우 뒷 요소들을 앞으로 한 칸씩 당기는 작업이 추가로 필요하기 때문에 가장 실행 시간이 많이 소요되게 됩니다.   
답:(1)   
3.   
예시 코드:   
```c
#include <stdio.h>
#include <stdlib.h>

typedef int element;
typedef struct ListNodeTag {
	element data;
	struct ListNodeTag *link;
}ListNode;

void insert_first(ListNode **head, element data) {
	ListNode *p = (ListNode *)malloc(sizeof(ListNode));
	if (p == NULL) {
		fprintf(stderr, "allocation error!");
		exit(1);
	}
	p->data = data;
	if (*head == NULL) {
		*head = p;
		p->link = *head;
	}
	else {
		p->link = (*head)->link;
		(*head)->link = p;
	}
}
void insert_last(ListNode **head, element data) {
	ListNode *p = (ListNode *)malloc(sizeof(ListNode));
	if (p == NULL) {
		fprintf(stderr, "allocation error!");
		exit(1);
	}
	p->data = data;
	if (*head == NULL) {
		*head = p;
		p->link = *head;
	}
	else {
		p->link = (*head)->link;
		(*head)->link = p;
		(*head) = p;
	}
}
ListNode *search(ListNode *head, element data) {
	if (head == NULL) return NULL;
	ListNode *p = head->link;
	do {
		if (p->data = data) {
			return p;
		}
		p = p->link;
	} while (p != head->link);
	return NULL;
}
void print_list(ListNode *head) {
	if (head == NULL) return;
	ListNode *p = head->link;
	do {
		printf("%d->", p->data);
		p = p->link;
	} while (p != head->link);
	printf("\n");
}
void free_list(ListNode **head) {
	if (head == NULL || *head == NULL) return;
	ListNode *p = (*head)->link;
	ListNode *q = NULL;
	while (p != *head) {
		q = p;
		p = p->link;
		free(q);
	}
	free(*head);
	*head = NULL;
}

int main() {
	ListNode *head = NULL;

	insert_first(&head, 3);
	insert_first(&head, 4);
	insert_last(&head, 2);
	insert_last(&head, 1);
	printf("%d\n", search(head, 3)->data);
	print_list(head);
	free_list(&head);

	return 0;
}
```   
4.   
예시 코드:   
```c
#include <stdio.h>
#include <stdlib.h>

typedef int element;
typedef struct ListNodeTag {
	element data;
	struct ListNodeTag *link;
}ListNode;

void insert_first(ListNode **head, element data) {
	ListNode *p = (ListNode *)malloc(sizeof(ListNode));
	if (p == NULL) {
		fprintf(stderr, "allocation error!");
		exit(1);
	}
	p->data = data;
	if (*head == NULL) {
		*head = p;
		p->link = *head;
	}
	else {
		p->link = (*head)->link;
		(*head)->link = p;
	}
}
void insert_last(ListNode **head, element data) {
	ListNode *p = (ListNode *)malloc(sizeof(ListNode));
	if (p == NULL) {
		fprintf(stderr, "allocation error!");
		exit(1);
	}
	p->data = data;
	if (*head == NULL) {
		*head = p;
		p->link = *head;
	}
	else {
		p->link = (*head)->link;
		(*head)->link = p;
		(*head) = p;
	}
}
int get_size(ListNode *head) {
	if (head == NULL) return 0;
	int rslt = 0;
	ListNode *p = head->link;
	do {
		p = p->link;
		rslt++;
	} while (p != head->link);
	return rslt;
}
void print_list(ListNode *head) {
	if (head == NULL) return;
	ListNode *p = head->link;
	do {
		printf("%d->", p->data);
		p = p->link;
	} while (p != head->link);
	printf("\n");
}
void free_list(ListNode **head) {
	if (head == NULL || *head == NULL) return;
	ListNode *p = (*head)->link;
	ListNode *q = NULL;
	while (p != *head) {
		q = p;
		p = p->link;
		free(q);
	}
	free(*head);
	*head = NULL;
}

int main() {
	ListNode *head = NULL;

	insert_first(&head, 3);
	insert_first(&head, 4);
	insert_last(&head, 2);
	insert_last(&head, 1);
	print_list(head);
	printf("%d\n", get_size(head));
	free_list(&head);

	return 0;
}
```    
5.    
먼저 이중 연결 리스트의 장점으로는 단순 연결 리스트나 원형 연결 리스트는 어떤 노드의 주소를 알고 있을 때 그 노드의 뒤에 있는 노드들에 접근 하는 것은 쉽지만, 앞에 있는 노드들에 접근하려면 다시 head부터 포인터 변수를 통해 순회하여 접근하여야 합니다. 하지만 이중 연결 리스트는 노드에 앞 노드의 주소를 저장하는 링크필드가 있기 때문에 이를 이용하여 앞에 있는 노드들에도 쉽게 접근할 수 있습니다.   
이중 연결 리스트의 단점으로는 단순 연결 리스트나 원형 연결 리스트의 노드들보다 링크필드가 하나 더 필요하므로 메모리를 더 많이 사용하게 됩니다. 또한, 구현이 조금 더 복잡하다는 단점도 있습니다.   

6.   
사실 이중 연결 리스트를 역순으로 순회하는 것이 아니라 리스트에 처음 부분에만 요소를 넣는 방법을 사용했습니다...(결과는 교재와 똑같이 나옵니다.)   
예시 코드:   
```c
#include <stdio.h>
#include <stdlib.h>

typedef int element;
typedef struct DListNodeTag {
	struct DListNodeTag *flink;
	element data;
	struct DListNodeTag *blink;
}DListNode;

void init(DListNode *head) {
	head->blink = head;
	head->flink = head;
}
void ins(DListNode *before, element data) {
	DListNode *p = (DListNode *)malloc(sizeof(DListNode));
	if (p == NULL) {
		fprintf(stderr, "Allocation error!");
		exit(1);
	}
	p->data = data;
	p->flink = before;
	p->blink = before->blink;
	before->blink = p;
	p->blink->flink = p;
}
void ins_reverse(DListNode *after, element data) {
	DListNode *p = (DListNode *)malloc(sizeof(DListNode));
	if (p == NULL) {
		fprintf(stderr, "Allocation Error!");
		exit(1);
	}
	p->data = data;
	p->blink = after;
	p->flink = after->flink;
	after->flink = p;
	p->flink->blink = p;
}
void del(DListNode *head, DListNode *removed) {
	if (head == removed) return;
	removed->flink->blink = removed->blink;
	removed->blink->flink = removed->flink;
	free(removed);
}
void print_list(DListNode *head) {
	DListNode *p = head->blink;
	while (p != head) {
		printf("<-| |%d| |-> ", p->data);
		p = p->blink;
	}
	printf("\n");
}
void print_list_reverse(DListNode *head) {
	DListNode *p = head->flink;
	printf("데이터를 역순으로 출력: ");
	while (p != head) {
		printf("%d ",p->data);
		p = p->flink;
	}
}

int main() {
	int num = 0;
	DListNode *head = (DListNode *)malloc(sizeof(DListNode));
	if (head == NULL) {
		fprintf(stderr, "Allocation error!");
		exit(1);
	}
	init(head);
	printf("데이터의 개수를 입력하시오 : ");
	scanf_s("%d", &num);
	for (int i = 1; i <= num; i++) {
		int input = 0;
		printf("노드 #%d의 데이터를 입력하시오: ", i);
		scanf_s("%d", &input);
		ins_reverse(head, input);
	}
	print_list_reverse(head);
	for (int i = 0; i < num; i++) {
		del(head, head->blink);
	}
	free(head);
	return 0;
}
```
7.   
예시 코드:   
```c
#include <stdio.h>
#include <stdlib.h>

typedef int element;
typedef struct DListNodeTag {
	struct DListNodeTag *flink;
	element data;
	struct DListNodeTag *blink;
}DListNode;

void init(DListNode *head) {
	head->blink = head;
	head->flink = head;
}
void ins(DListNode *before, element data) {
	DListNode *p = (DListNode *)malloc(sizeof(DListNode));
	if (p == NULL) {
		fprintf(stderr, "Allocation error!");
		exit(1);
	}
	p->data = data;
	p->flink = before;
	p->blink = before->blink;
	before->blink = p;
	p->blink->flink = p;
}
void del(DListNode *head, DListNode *removed) {
	if (head == removed) return;
	removed->flink->blink = removed->blink;
	removed->blink->flink = removed->flink;
	free(removed);
}
DListNode *search(DListNode *head, element data) {
	if (head == NULL || head->blink == NULL) return NULL;
	DListNode *p = head->blink;
	while (p != head) {
		if (p->data == data) return p;
		p = p->blink;
	}
	return NULL;
}
void print_list(DListNode *head) {
	DListNode *p = head->blink;
	while (p != head) {
		printf("<-| |%d| |-> ", p->data);
		p = p->blink;
	}
	printf("\n");
}

int main() {
	int num = 0;
	DListNode *head = (DListNode *)malloc(sizeof(DListNode));
	if (head == NULL) {
		fprintf(stderr, "Allocation error!");
		exit(1);
	}
	init(head);
	for (int i = 0; i < 5; i++) {
		ins(head, i);
		print_list(head);
	}
	printf("%d\n", search(head, 3)->data);
	for (int i = 0; i < 5; i++) {
		del(head, head->blink);
		print_list(head);
	}
	free(head);
	return 0;
}
```
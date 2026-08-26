책을 안 읽고 문제만 푸신 분들도 있는 것 같아 최대한 모든 내용을 이해한 후 풀어보고 다른 분들의 답들도 확인해 본 뒤 이 글을 적습니다.

물론 제 풀이도 오답이 당연히 있을 것이고, 오답에 대한 피드백은 적극적으로 수용하겠습니다.   

연습 문제를 풀기 전 공부했던 코드를 재사용해가며 문제를 풀어 예시 코드에 불필요한 코드들이 들어가 있는 점 양해 부탁드립니다.

읽어주셔서 감사합니다.   
# 연습문제 정답   

1.   
단순 연결 리스트와 이중 연결 리스트, 헤더 노드를 가지는 단순 연결 리스트는 리스트의 마지막 노드의 링크가 가리킬 곳이 없어 NULL 포인터가 존재하게 됩니다. 하지만 원형 연결 리스트의 마지막 노드의 링크는 제일 처음의 노드를 가리키게 되기 때문에 NULL포인터가 존재 하지 않습니다.   
답: (2)   

2.    
문제의 자료구조들 중 n번째 요소를 가장 빠르게 탐색할 수 있는 자료구조는 배열로, 배열은 인덱스를 통해 요소에 접근하면 되므로 O(1)의 시간복잡도를 가집니다.   
답: (1)   

3.   
단순 연결 리스트에서 마지막 노드의 링크가 NULL 포인터가 됩니다. 따라서 last->link = NULL이 참이 됩니다.   
답: (3)   

4.    
단순 연결 리스트에서 현재 노드의 링크가 다음 노드를 가리키게 됩니다. 따라서 p->link를 p에 할당해주어야 합니다.   
답: (c)   

5.   
4번에서 상술한 바와 같습니다.   
답: p = p->link;   

6.   
단순 연결 리스트에서 일반적으로 이전 노드로 가는 방법은 없으나(제가 모르는 방법이 또 있지 않다면), 이 문제에서는 p가 이전 노드를 가리켜주고 있으므로 p가 가리키는 주소값을 q에 할당해주면 됩니다.   
답: q = p;   

7.   
저 코드를 한국어로 번역하면 p에 list->head를 할당한 뒤 p에 p의 링크가 가리키는 주소값을 할당하는 것을 반복하고 p의 링크가 NULL이 되면 멈추는 것입니다. p가 D를 data로 가지는 노드를 가리키게 되면 p->link가 NULL이 되므로 이 코드의 동작이 끝난 뒤에 p는 D를 data로 가지는 노드를 가리키게 됩니다.   

8.   
6번에서 상술한 바와 같이 단순 연결 리스트에서 일반적으로 이전 노드로 가는 방법이 없기 때문에 마지막 노드를 삭제하는 연산을 하게되면 last가 삭제한 후의 마지막 요소를 가리키게 하기 위해서 다시 처음부터 마지막 요소까지 링크를 따라 이동해야 하므로 O(n) 시간이 걸리게 됩니다.   
답: (4)   

9.   
예시 코드:   
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef int element;
typedef struct ListNodeTag {
	element data;
	ListNodeTag *link;
}ListNode;

ListNode *ins_first(ListNode *head, element item) {
	ListNode *p = (ListNode *)malloc(sizeof(ListNode));
	if (p == NULL) return head;
	p->data = item;
	p->link = head;
	head = p;
	return head;
}
ListNode *ins(ListNode *head, ListNode *pre, element item) {
	ListNode *p = (ListNode *)malloc(sizeof(ListNode));
	if (p == NULL) return head;
	p->data = item;
	p->link = pre->link;
	pre->link = p;
	return head;
}
ListNode *del_first(ListNode *head) {
	ListNode *p;
	if (head == NULL) return NULL;
	p = head;
	head = head->link;
	free(p);
	return head;
}
ListNode *del(ListNode *head, ListNode *pre) {
	ListNode *p;
	if (pre->link == NULL) return head;
	p = pre->link;
	pre->link = p->link;
	free(p);
	return head;
}
element get_entry(ListNode *head, int index) {
	ListNode *p;
	if (index < 0 || head == NULL) return -1;
	p = head;
	for (int i = 0; i < index; i++) {
		if (p->link == NULL) return -1;
		p = p->link;
	}
	return p->data;
}
int get_length(ListNode *head) {
	int len = 0;
	ListNode *p = head;
	while (p != NULL) {
		len++;
		p = p->link;
	}
	return len;
}

ListNode *reverse_list(ListNode *head) {
	if (head == NULL) return NULL;
	ListNode *p1, *p2, *p3;
	p1 = head;
	p2 = NULL;
	while (p1 != NULL) {
		p3 = p2;
		p2 = p1;
		p1 = p1->link;
		p2->link = p3;
	}
	return p2;
}
void print_list(ListNode *head) {
	if (head == NULL) return;
	ListNode *p = head;
	printf("%d", p->data);
	p = p->link;
	while (p != NULL) {
		printf("->");
		printf("%d", p->data);
		p = p->link;
	}
}
ListNode *create_list(ListNode *head) {
	ListNode *p = head;
	int num1 = 0;
	element num2 = 0;
	printf("노드의 개수: ");
	scanf_s("%d", &num1);
	for (int i = 1; i <= num1; i++) {
		printf("노드 #%d 데이터: ", i);
		scanf_s("%d", &num2);
		head = ins_first(head, num2);
	}
	head = reverse_list(head);
	print_list(head);
	printf("\n");
	return head;
}

int main() {
	ListNode *head1 = NULL;
	head1 = create_list(head1);
	while (head1 != NULL) {
		head1 = del_first(head1);
	}
	return 0;
} 
```
10.   
예시 코드:
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef int element;
typedef struct ListNodeTag {
	element data;
	ListNodeTag *link;
}ListNode;

ListNode *ins_first(ListNode *head, element item) {
	ListNode *p = (ListNode *)malloc(sizeof(ListNode));
	if (p == NULL) return head;
	p->data = item;
	p->link = head;
	head = p;
	return head;
}
ListNode *ins(ListNode *head, ListNode *pre, element item) {
	ListNode *p = (ListNode *)malloc(sizeof(ListNode));
	if (p == NULL) return head;
	p->data = item;
	p->link = pre->link;
	pre->link = p;
	return head;
}
ListNode *del_first(ListNode *head) {
	ListNode *p;
	if (head == NULL) return NULL;
	p = head;
	head = head->link;
	free(p);
	return head;
}
ListNode *del(ListNode *head, ListNode *pre) {
	ListNode *p;
	if (pre->link == NULL) return head;
	p = pre->link;
	pre->link = p->link;
	free(p);
	return head;
}
element get_entry(ListNode *head, int index) {
	ListNode *p;
	if (index < 0 || head == NULL) return -1;
	p = head;
	for (int i = 0; i < index; i++) {
		if (p->link == NULL) return -1;
		p = p->link;
	}
	return p->data;
}
int get_length(ListNode *head) {
	int len = 0;
	ListNode *p = head;
	while (p != NULL) {
		len++;
		p = p->link;
	}
	return len;
}
ListNode *reverse_list(ListNode *head) {
	if (head == NULL) return NULL;
	ListNode *p1, *p2, *p3;
	p1 = head;
	p2 = NULL;
	while (p1 != NULL) {
		p3 = p2;
		p2 = p1;
		p1 = p1->link;
		p2->link = p3;
	}
	return p2;
}
void print_list(ListNode *head) {
	if (head == NULL) return;
	ListNode *p = head;
	printf("%d", p->data);
	p = p->link;
	while (p != NULL) {
		printf("->");
		printf("%d", p->data);
		p = p->link;
	}
}
ListNode *create_list(ListNode *head) {
	ListNode *p = head;
	int num1 = 0;
	element num2 = 0;
	printf("노드의 개수: ");
	scanf_s("%d", &num1);
	for (int i = 1; i <= num1; i++) {
		printf("노드 #%d 데이터: ", i);
		scanf_s("%d", &num2);
		head = ins_first(head, num2);
	}
	printf("연결 리스트 노드의 개수: %d", get_length(head));
	printf("\n");
	return head;
}

int main() {
	ListNode *head1 = NULL;
	head1 = create_list(head1);
	while (head1 != NULL) {
		head1 = del_first(head1);
	}
	return 0;
}

```
11.   
예시 코드:   
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef int element;
typedef struct ListNodeTag {
	element data;
	ListNodeTag *link;
}ListNode;

ListNode *ins_first(ListNode *head, element item) {
	ListNode *p = (ListNode *)malloc(sizeof(ListNode));
	if (p == NULL) return head;
	p->data = item;
	p->link = head;
	head = p;
	return head;
}
ListNode *ins(ListNode *head, ListNode *pre, element item) {
	ListNode *p = (ListNode *)malloc(sizeof(ListNode));
	if (p == NULL) return head;
	p->data = item;
	p->link = pre->link;
	pre->link = p;
	return head;
}
ListNode *del_first(ListNode *head) {
	ListNode *p;
	if (head == NULL) return NULL;
	p = head;
	head = head->link;
	free(p);
	return head;
}
ListNode *del(ListNode *head, ListNode *pre) {
	ListNode *p;
	if (pre->link == NULL) return head;
	p = pre->link;
	pre->link = p->link;
	free(p);
	return head;
}
element get_entry(ListNode *head, int index) {
	ListNode *p;
	if (index < 0 || head == NULL) return -1;
	p = head;
	for (int i = 0; i < index; i++) {
		if (p->link == NULL) return -1;
		p = p->link;
	}
	return p->data;
}
int get_length(ListNode *head) {
	int len = 0;
	ListNode *p = head;
	while (p != NULL) {
		len++;
		p = p->link;
	}
	return len;
}
int get_sum(ListNode *head) {
	int sum = 0;
	ListNode *p = head;
	while (p != NULL) {
		sum += p->data;
		p = p->link;
	}
	return sum;
}
ListNode *reverse_list(ListNode *head) {
	if (head == NULL) return NULL;
	ListNode *p1, *p2, *p3;
	p1 = head;
	p2 = NULL;
	while (p1 != NULL) {
		p3 = p2;
		p2 = p1;
		p1 = p1->link;
		p2->link = p3;
	}
	return p2;
}
void print_list(ListNode *head) {
	if (head == NULL) return;
	ListNode *p = head;
	printf("%d", p->data);
	p = p->link;
	while (p != NULL) {
		printf("->");
		printf("%d", p->data);
		p = p->link;
	}
}
ListNode *create_list(ListNode *head) {
	ListNode *p = head;
	int num1 = 0;
	element num2 = 0;
	printf("노드의 개수: ");
	scanf_s("%d", &num1);
	for (int i = 1; i <= num1; i++) {
		printf("노드 #%d 데이터: ", i);
		scanf_s("%d", &num2);
		head = ins_first(head, num2);
	}
	printf("연결 리스트의 데이터 합: %d", get_sum(head));
	printf("\n");
	return head;
}

int main() {
	ListNode *head1 = NULL;
	head1 = create_list(head1);
	while (head1 != NULL) {
		head1 = del_first(head1);
	}
	return 0;
}
```
12.   
예시 코드:   
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef int element;
typedef struct ListNodeTag {
	element data;
	ListNodeTag *link;
}ListNode;

ListNode *ins_first(ListNode *head, element item) {
	ListNode *p = (ListNode *)malloc(sizeof(ListNode));
	if (p == NULL) return head;
	p->data = item;
	p->link = head;
	head = p;
	return head;
}
ListNode *ins(ListNode *head, ListNode *pre, element item) {
	ListNode *p = (ListNode *)malloc(sizeof(ListNode));
	if (p == NULL) return head;
	p->data = item;
	p->link = pre->link;
	pre->link = p;
	return head;
}
ListNode *del_first(ListNode *head) {
	ListNode *p;
	if (head == NULL) return NULL;
	p = head;
	head = head->link;
	free(p);
	return head;
}
ListNode *del(ListNode *head, ListNode *pre) {
	ListNode *p;
	if (pre->link == NULL) return head;
	p = pre->link;
	pre->link = p->link;
	free(p);
	return head;
}
element get_entry(ListNode *head, int index) {
	ListNode *p;
	if (index < 0 || head == NULL) return -1;
	p = head;
	for (int i = 0; i < index; i++) {
		if (p->link == NULL) return -1;
		p = p->link;
	}
	return p->data;
}
int get_length(ListNode *head) {
	int len = 0;
	ListNode *p = head;
	while (p != NULL) {
		len++;
		p = p->link;
	}
	return len;
}
void count_element(ListNode *head) {
	int num, count = 0;
	printf("탐색할 값을 입력하시오: ");
	scanf_s("%d", &num);
	if (head == NULL) return;
	ListNode *p = head;
	while (p != NULL) {
		if (p->data == num) count++;
		p = p->link;
	}
	printf("%d는 연결 리스트에서 %d번 나타납니다.",num,count);
}
ListNode *reverse_list(ListNode *head) {
	if (head == NULL) return NULL;
	ListNode *p1, *p2, *p3;
	p1 = head;
	p2 = NULL;
	while (p1 != NULL) {
		p3 = p2;
		p2 = p1;
		p1 = p1->link;
		p2->link = p3;
	}
	return p2;
}
void print_list(ListNode *head) {
	if (head == NULL) return;
	ListNode *p = head;
	printf("%d", p->data);
	p = p->link;
	while (p != NULL) {
		printf("->");
		printf("%d", p->data);
		p = p->link;
	}
}
ListNode *create_list(ListNode *head) {
	ListNode *p = head;
	int num1 = 0;
	element num2 = 0;
	printf("노드의 개수: ");
	scanf_s("%d", &num1);
	for (int i = 1; i <= num1; i++) {
		printf("노드 #%d 데이터: ", i);
		scanf_s("%d", &num2);
		head = ins_first(head, num2);
	}
	count_element(head);
	printf("\n");
	return head;
}

int main() {
	ListNode *head1 = NULL;
	head1 = create_list(head1);
	while (head1 != NULL) {
		head1 = del_first(head1);
	}
	return 0;
}
```
13.   
예시 코드:   
```c
ListNode *del_element(ListNode *head, element item) {
	if (head == NULL) return NULL;
	if (head->data == item) {
		ListNode *q;
		q = head;
		head = head->link;
		free(q);
		return head;
	}
	ListNode *p = head;
	while (p->link != NULL) {
		if (p->link->data == item) {
			ListNode *q = p->link;
			p->link = q->link;
			free(q);
			return head;
		}
		p = p->link;
	}
	return head;
}
```
14.   
예시  코드:    
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct elementTag {
	const char* name;
	int age;
	float height;
}element;
typedef struct ListNodeTag {
	element data;
	struct ListNodeTag *link;
}ListNode;

ListNode *ins_first(ListNode *head, element item) {
	ListNode *p = (ListNode *)malloc(sizeof(ListNode));
	if (p == NULL) return head;
	p->data = item;
	p->link = head;
	head = p;
	return head;
}
ListNode *ins(ListNode *head, ListNode *pre, element item) {
	ListNode *p = (ListNode *)malloc(sizeof(ListNode));
	if (p == NULL) return head;
	p->data = item;
	p->link = pre->link;
	pre->link = p;
	return head;
}
ListNode *del_first(ListNode *head) {
	ListNode *p;
	if (head == NULL) return NULL;
	p = head;
	head = head->link;
	free(p);
	return head;
}
ListNode *del(ListNode *head, ListNode *pre) {
	ListNode *p;
	if (pre->link == NULL) return head;
	p = pre->link;
	pre->link = p->link;
	free(p);
	return head;
}
//element get_entry(ListNode *head, int index) {
//	ListNode *p;
//	if (index < 0 || head == NULL) return -1;
//	p = head;
//	for (int i = 0; i < index; i++) {
//		if (p->link == NULL) return -1;
//		p = p->link;
//	}
//	return p->data;
//}
ListNode *reverse_list(ListNode *head) {
	if (head == NULL) return NULL;
	ListNode *p1, *p2, *p3;
	p1 = head;
	p2 = NULL;
	while (p1 != NULL) {
		p3 = p2;
		p2 = p1;
		p1 = p1->link;
		p2->link = p3;
	}
	return p2;
}
void print_list(ListNode *head) {
	if (head == NULL) return;
	ListNode *p = head;
	printf("%s ", p->data.name);
	printf("%d ", p->data.age);
	printf("%lf", p->data.height);
	p = p->link;
	while (p != NULL) {
		printf("->");
		printf("%s ", p->data.name);
		printf("%d ", p->data.age);
		printf("%lf", p->data.height);
		p = p->link;
	}
}

int main() {
	ListNode *head1 = NULL;
	element s = {"choi", 30, 1.3};
	head1 =ins_first(head1, s);
	s = { "lee", 48, 1.4 };
	head1 = ins_first(head1, s);
	s = { "park", 27, 1.2 };
	head1 = ins_first(head1, s);
	s = { "kim", 34, 1.7 };
	head1 = ins_first(head1, s);
	print_list(head1);
	while (head1 != NULL) {
		head1 = del_first(head1);
	}
	return 0;
}
```
15.   
예시 코드:   
```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef int element;
typedef struct rsltTag{
	int max;
	int min;
}rslt;
typedef struct ListNodeTag {
	element data;
	ListNodeTag *link;
}ListNode;

ListNode *ins_first(ListNode *head, element item) {
	ListNode *p = (ListNode *)malloc(sizeof(ListNode));
	if (p == NULL) return head;
	p->data = item;
	p->link = head;
	head = p;
	return head;
}
ListNode *ins(ListNode *head, ListNode *pre, element item) {
	ListNode *p = (ListNode *)malloc(sizeof(ListNode));
	if (p == NULL) return head;
	p->data = item;
	p->link = pre->link;
	pre->link = p;
	return head;
}
ListNode *del_first(ListNode *head) {
	ListNode *p;
	if (head == NULL) return NULL;
	p = head;
	head = head->link;
	free(p);
	return head;
}
ListNode *del(ListNode *head, ListNode *pre) {
	ListNode *p;
	if (pre->link == NULL) return head;
	p = pre->link;
	pre->link = p->link;
	free(p);
	return head;
}
element get_entry(ListNode *head, int index) {
	ListNode *p;
	if (index < 0 || head == NULL) return -1;
	p = head;
	for (int i = 0; i < index; i++) {
		if (p->link == NULL) return -1;
		p = p->link;
	}
	return p->data;
}
ListNode *reverse_list(ListNode *head) {
	if (head == NULL) return NULL;
	ListNode *p1, *p2, *p3;
	p1 = head;
	p2 = NULL;
	while (p1 != NULL) {
		p3 = p2;
		p2 = p1;
		p1 = p1->link;
		p2->link = p3;
	}
	return p2;
}
int search_max_min(ListNode *head, rslt* rslt) {
	if (head == NULL || rslt == NULL) return -1;
	rslt->min = head->data;
	rslt->max = head->data;
	ListNode *p = head->link;
	while (p != NULL) {
		if (rslt->min > p->data) {
			rslt->min = p->data;
		}
		if (rslt->max < p->data) {
			rslt->max = p->data;
		}
		p = p->link;
	}
	return 0;
}
void print_list(ListNode *head) {
	if (head == NULL) return;
	ListNode *p = head;
	printf("%d", p->data);
	p = p->link;
	while (p != NULL) {
		printf("->");
		printf("%d", p->data);
		p = p->link;
	}
}
int main() {
	ListNode *head1 = NULL;
	rslt rslt1;
	head1 = ins_first(head1, 2);
	head1 = ins_first(head1, 123213);
	head1 = ins_first(head1, -123123);
	head1 = ins_first(head1, 3);
	head1 = ins_first(head1, 8);
	if (search_max_min(head1, &rslt1) == 0) {
		printf("연결 리스트의 값들 중 최솟값은 %d이고 최댓값은 %d입니다.\n", rslt1.min, rslt1.max);
	}
	while (head1 != NULL) {
		head1 = del_first(head1);
	}
	return 0;
}
```
16.   
예시 코드:   
```c
ListNode *del_even_node(ListNode *head) {
	if (head == NULL) return NULL;
	ListNode *p = head;
	while (p != NULL && p->link != NULL) {
		ListNode *q = p->link;
		p->link = q->link;
		p = p->link;
		free(q);
	}
	return head;
}
```
17.   
연결 리스트의 마지막 노드를 가리켜주는 포인터 변수가 존재할 때 연결 리스트의 마지막에 노드를 연결하는 것은 O(1)시간이 소요되고, alternate함수는 리스트 A, B의 전체 노드를 C에 연결한다고 생각 할 수 있으므로 A와 B의 전체 데이터 수를 N이라고 할 때 시간 복잡도는 O(n)이 됩니다.   
예시 코드:   
```c
ListNode *alternate(ListNode *head1, ListNode *head2) {
	ListNode *head3 = NULL;
	ListNode *p = head1;
	ListNode *q = head2;
	ListNode *r = NULL;
	while (p != NULL || q != NULL) {
		if (p != NULL) {
			if (head3 == NULL) {
				head3 = p;
				r = p;
			}
			else {
				r->link = p;
				r = p;
			}
			p = p->link;
		}
		if (q != NULL) {
			if (head3 == NULL) {
				head3 = q;
				r = q;
			}
			else {
				r->link = q;
				r = q;
			}
			q = q->link;
		}
	}
	return head3;
}
```
18.   
17번의 예시 코드에서 매 반복마다 a에 있는 노드들과 b에 있는 노드들 중 먼저 삽입할 노드를 고르는 로직이 추가되었고, 이 로직은 한 번의 반복마다 O(1)시간을 소요합니다. 따라서 전체 함수의 시간 복잡도는 17번과 똑같이 a, b의 전체 데이터 수에 비례한 O(n)의 시간 복잡도를 가지게 됩니다.  
예시 코드:   
```c
ListNode *merge(ListNode *head1, ListNode *head2) {
	if (head1 == NULL) return head2;
	if (head2 == NULL) return head1;

	ListNode *head3 = NULL;
	ListNode *p = head1;
	ListNode *q = head2;
	ListNode *r = NULL;
	while (p != NULL && q != NULL) {
		if (p->data > q->data) {
			if (q != NULL) {
				if (head3 == NULL) {
					head3 = q;
					r = q;
				}
				else {
					r->link = q;
					r = q;
				}
				q = q->link;
			}
		}
		else if (p->data <= q->data) {
			if (p != NULL) {
				if (head3 == NULL) {
					head3 = p;
					r = p;
				}
				else {
					r->link = p;
					r = p;
				}
				p = p->link;
			}
		}
	}
	if (p != NULL) r->link = p;
	else if (q != NULL) r->link = q;
	return head3;
}
```
19.   
17번, 18번과 다르게 C의 노드들을 A, B로 이동시키되 이 함수가 C를 변경하면 안 된다는 조건이 붙었습니다.
하지만 제가 생각한 것이 맞다면 C의 노드들을 이동시키면 무조건 C가 변경될 수 밖에 없는 것 같습니다.
따라서 함수가 C를 변경하지 않는 것에 초점을 두어 반복할 때마다 새 노드를 만들고 데이터만 붙여온 뒤 리스트에 연결하도록 만들었습니다.
예시 코드:   
```c
void split(ListNode *C, ListNode **A, ListNode **B) {
	ListNode *p = C;
	ListNode *q = NULL;
	ListNode *r = NULL;
	ListNode *s = NULL;
	int num = 1;
	while (p != NULL) {
		if(num % 2 == 1){ // 홀수 일 때
			s = (ListNode *)malloc(sizeof(ListNode));
			s->data = p->data;
			s->link = NULL;
			if (*A == NULL) {
				*A = s;
			}
			else {
				q->link = s;
			}
			q = s;
		}
		else { // 짝수 일 때
			s = (ListNode *)malloc(sizeof(ListNode));
			s->data = p->data;
			s->link = NULL;
			if (*B == NULL) {
				*B = s;
			}
			else {
				r->link = s;
			}
			r = s;
		}
		p = p->link;
		num++;
	}
}
```
20.   
예시 코드:   
```c
#include <stdio.h>
#include <stdlib.h>

typedef struct elementTag {
	int coef;
	int expon;
}element;
typedef struct ListNodeTag {
	element data;
	struct ListNodeTag *link;
}ListNode;
typedef struct ListTypeTag {
	int size;
	ListNode *head;
	ListNode *tail;
}ListType;

void error(const char *message) {
	fprintf(stderr, "%s\n", message);
	exit(1);
}
ListType *create_list() {
	ListType *list = (ListType *)malloc(sizeof(ListType));
	if (list == NULL) error("메모리 할당 오류");
	list->size = 0;
	list->head = NULL;
	list->tail = NULL;
	return list;
}
void ins_last(ListType *list, element *item) {
	ListNode *node = (ListNode *)malloc(sizeof(ListNode));
	if (node == NULL) error("메모리 할당 오류");
	node->data.coef = item->coef;
	node->data.expon = item->expon;
	node->link = NULL;
	if (list->tail == NULL) {
		list->head = node;
		list->tail = node;
	}
	else {
		list->tail->link = node;
		list->tail = node;
	}
	list->size++;
}
void free_list(ListType *list) {
	if (list == NULL) return;
	ListNode *p = list->head;
	while (p != NULL) {
		ListNode *next = p->link;
		free(p);
		p = next;
	}
	free(list);
}
void add_poly(ListType *a, ListType *b, ListType *c) {
	element item;
	if (a == NULL || b == NULL || c == NULL) error("error!");
	ListNode *p = a->head;
	ListNode *q = b->head;
	while (p != NULL && q != NULL) {
		if (p->data.expon == q->data.expon) {
			item.coef = p->data.coef + q->data.coef;
			if (item.coef == 0) {
				p = p->link;
				q = q->link;
				continue;
			}
			item.expon = p->data.expon;
			ins_last(c, &item);
			p = p->link;
			q = q->link;
		}
		else if (p->data.expon < q->data.expon) {
			item.coef = q->data.coef;
			item.expon = q->data.expon;
			ins_last(c, &item);
			q = q->link;
		}
		else {
			item.coef = p->data.coef;
			item.expon = p->data.expon;
			ins_last(c, &item);
			p = p->link;
		}
	}
	while (p != NULL) {
		item.coef = p->data.coef;
		item.expon = p->data.expon;
		ins_last(c, &item);
		p = p->link;
	}
	while (q != NULL) {
		item.coef = q->data.coef;
		item.expon = q->data.expon;
		ins_last(c, &item);
		q = q->link;
	}
}
void poly_print(ListType *a) {
	if (a == NULL) error("parameter error");
	ListNode *p = a->head;
	printf("%dx^%d", p->data.coef, p->data.expon);
	p = p->link;
	while (p != NULL) {
		printf(" + ");
		printf("%dx^%d", p->data.coef, p->data.expon);
		p = p->link;
	}
	printf("\n");
}

int main() {
	ListType *a;
	ListType *b;
	ListType *c;
	a = create_list();
	b = create_list();
	c = create_list();
	element item = { 3, 6 };
	ins_last(a, &item);
	item = { 7, 3 };
	ins_last(a, &item);
	item = { -2, 2 };
	ins_last(a, &item);
	item = { -9, 0 };
	ins_last(a, &item);
	item = { -2, 6 };
	ins_last(b, &item);
	item = { -4, 4 };
	ins_last(b, &item);
	item = { 6, 2 };
	ins_last(b, &item);
	item = { 6, 1 };
	ins_last(b, &item);
	item = { 1, 0 };
	ins_last(b, &item);
	add_poly(a, b, c);
	poly_print(a);
	poly_print(b);
	poly_print(c);

	free_list(a);
	free_list(b);
	free_list(c);
	return 0;
}
```
21.   
예시 코드:   
```c
int poly_eval(ListType *poly, int var) {
	if (poly->head == NULL) return -1;
	ListNode *p = poly->head;
	int rslt = 0;
	while (p != NULL) {
		int tmp = 1;
		for (int i = 0; i < p->data.expon; i++)
			tmp *= var;
		tmp *= p->data.coef;
		rslt += tmp;
		p = p->link;
	}
	return rslt;
}
```
22.   
is_in_list(list, item)연산은 인자로 받는 list가 정렬되어 있기 때문에 이진 탐색을 이용하면 시간 복잡도를 O(log n)으로 줄일 수 있으나 이진 탐색은 chap13에서 다루는 것 같아 일단은 선형 탐색으로 구현하였습니다.   
예시 코드:   
```c
#include <stdio.h>
#include <stdlib.h>
#define MAX_ARRAY_SIZE 100
typedef int element;
typedef struct arrayTag{
	element data[MAX_ARRAY_SIZE];
	int size;
}array;

void add(array *arr, element item) {
	if (arr->size >= MAX_ARRAY_SIZE) {
		fprintf(stderr, "리스트가 포화상태입니다.");
		exit(1);
	}
	for (int i = 0; i < arr->size; i++) {
		if (arr->data[i] >= item) {
			for (int j = arr->size; j > i; j--) {
				arr->data[j] = arr->data[j - 1];
			}
			arr->data[i] = item;
			arr->size++;
			return;
		}
	}
	arr->data[arr->size++] = item;
}
void delete_element(array *arr, element item) {
	for (int i = 0; i < arr->size - 1; i++) {
		if (item == arr->data[i]) {
			for (int j = i; j < arr->size; j++) {
				arr->data[j] = arr->data[j + 1];
			}
			arr->size--;
			return;
		}
	}
}
void clear(array *arr) { // clear함수이자 초기화 함수
	if (arr == NULL) return;
	arr->size = 0;
}
void is_in_list(array *arr, element item) {
	for (int i = 0; i < arr->size; i++) {
		if (item == arr->data[i]) {
			printf("리스트 안에 %d가 있습니다.\n", item);
			return;
		}
	}
	printf("리스트 안에 %d가 없습니다.\n", item);
}
int get_length(array *arr) {
	return arr->size;
}
void is_empty(array *arr) {
	if (arr->size == 0) {
		printf("리스트가 공백상태입니다.\n");
	}
	else {
		printf("리스트가 공백상태가 아닙니다.\n");
	}
}
void is_full(array *arr) {
	if (arr->size == MAX_ARRAY_SIZE) {
		printf("리스트가 포화상태입니다.\n");
	}
	else {
		printf("리스트가 포화상태가 아닙니다.\n");
	}
}
void display(array *arr) {
	for (int i = 0; i < arr->size; i++) {
		printf("%d ", arr->data[i]);
	}
	printf("\n");
}
int main() {
	array arr = {};
	clear(&arr);
	add(&arr, 1);
	display(&arr);
	add(&arr, 2);
	display(&arr);
	add(&arr, 3);
	display(&arr);
	add(&arr, 5);
	display(&arr);
	add(&arr, 6);
	display(&arr);
	add(&arr, 7);
	display(&arr);
	add(&arr, 4);
	display(&arr);
	delete_element(&arr, 4);
	display(&arr);
	is_in_list(&arr, 4);
	is_in_list(&arr, 5);
	printf("이 리스트의 길이는 %d입니다.\n", get_length(&arr));
	is_empty(&arr);
	is_full(&arr);
	clear(&arr);
	display(&arr);
	is_empty(&arr);
	return 0;
}
```
23.   
연결 리스트를 구현할 때 메모리가 필요할 때마다 힙에서 메모리를 동적으로 할당받도록 만들었기 때문에 포화상태를 검사하는 is_full(list)은 구현하지 않았습니다.   
코드 예시:   
```c
#include <stdio.h>
#include <stdlib.h>
typedef int element;
typedef struct ListNodeTag {
	element data;
	struct ListNodeTag *link;
}ListNode;
typedef struct ListTypeTag {
	int size;
	ListNode *head;
	ListNode *tail;
}ListType;
void add(ListType *list, element item) {
	if (list == NULL) return;
	ListNode *p = (ListNode *)malloc(sizeof(ListNode));
	ListNode *q;
	if (p == NULL) {
		fprintf(stderr, "alloc error!");
		exit(1);
	}
	p->data = item;
	if (list->head == NULL) {
		p->link = NULL;
		list->head = p;
		list->tail = p;
		list->size++;
		return;
	}
	q = list->head;
	if (q->data >= item) {
		p->link = q;
		list->head = p;
		list->size++;
		return;
	}
	while (q->link != NULL && q->link->data < item) { 
		q = q->link;
	}
	p->link = q->link;
	q->link = p;
	if (p->link == NULL) {
		list->tail = p;
	}
	list->size++;
}
void del_element(ListType *list, element item) {
	if (list == NULL || list->head == NULL) return;
	ListNode *p = list->head;
	ListNode *q = NULL;

	while (p != NULL && p->data != item) {
		q = p;
		p = p->link;
}
	if (p == NULL) return; // 찾는 값이 없을 때
	if (p == list->head) {
		if (list->size == 1) { // 리스트에 단 하나의 노드만 있을 때
			list->head = NULL;
			list->tail = NULL;
			free(p);
			list->size--;
			return;
		}
		list->head = p->link; // 여러 개의 노드가 있는데 첫 번째 노드를 지울 때
		free(p);
		list->size--;
		return;
	}
	q->link = p->link;
	free(p);
	list->size--;
	if (q->link == NULL) {
		list->tail = q;
	}
	return;
}
void clear(ListType *list) {
	if (list == NULL || list->head == NULL) return;
	ListNode *p = list->head;
	list->tail = NULL;
	list->size = 0;
	while (p != NULL) {
		list->head = p->link;
		free(p);
		p = list->head;
	}
}
void is_in_list(ListType *list, element item) {
	if (list == NULL) return;
	if (list->size == 0) {
		printf("리스트가 공백상태입니다.\n");
		return;
	}
	ListNode *p = list->head;
	while (p != NULL) {
		if (p->data == item) {
			printf("리스트에 %d가 있습니다.\n", item);
			return;
		}
		p = p->link;
	}
	printf("리스트에 %d가 없습니다.\n", item);
}
int get_length(ListType *list) {
	if (list == NULL) return -1;
	return list->size;
}
void is_empty(ListType *list) {
	if (list == NULL) return;
	if (list->size == 0) {
		printf("리스트가 공백상태입니다.\n");
		return;
	}
	printf("리스트가 공백상태가 아닙니다\n");
}
void display(ListType *list) {
	if (list == NULL || list->head == NULL) return;
	ListNode *p = list->head;
	printf("%d", p->data);
	p = p->link;
	while (p != NULL) {
		printf(" -> ");
		printf("%d", p->data);
		p = p->link;
	}
	printf("\n");
}

int main() {
	ListType *p = (ListType *)malloc(sizeof(ListType));
	if (p == NULL) {
		printf("allocation error!\n");
		exit(1);
	};
	p->head = NULL;
	p->tail = NULL;
	p->size = NULL;
	add(p, 6);
	add(p, 3);
	add(p, 4);
	add(p, 5);
	add(p, 2);
	add(p, 1);
	del_element(p, 6);
	is_in_list(p, 5);
	is_in_list(p, 6);
	is_empty(p);
	display(p);
	clear(p);
	is_empty(p);
	free(p);
	return 0;
}
```
24.   
예시 코드:    
```c
#include <stdio.h>
#include <stdlib.h>
typedef int element;
typedef struct ListNodeTag {
	int row;
	int col;
	element data;
	struct ListNodeTag *link;
}ListNode;
typedef struct ListTypeTag {
	int max_row;
	int max_col;
	ListNode *head;
}ListType;
void add(ListType *list, int row, int col, element item) {
	if (list == NULL) return;
	if (row <= 0 || col <= 0) {
		printf("잘못된 행이나 열을 입력하셨습니다.\n");
		return;
	}
	if (row > list->max_row) list->max_row = row;
	if (col > list->max_col) list->max_col = col;
	ListNode *p = (ListNode *)malloc(sizeof(ListNode));
	if (p == NULL) {
		fprintf(stderr, "Allocation error!");
		exit(1);
	}
	p->row = row;
	p->col = col;
	p->data = item;
	p->link = NULL;
	ListNode *q = list->head;
	ListNode *r = NULL;
	while (q != NULL && (q->row < row || (q->row == row && q->col < col))) {
		r = q;
		q = q->link;
	}
	if (r == NULL) {
		p->link = list->head;
		list->head = p;
		return;
	}
	r->link = p;
	p->link = q;
}
void clear(ListType *list) {
	if (list == NULL|| list->head == NULL) return;
	ListNode *p = list->head;
	while (p != NULL) {
		list->head = p->link;
		free(p);
		p = list->head;
	}
	list->max_row = 0;
	list->max_col = 0;
}
void display(ListType *list) {
	if (list == NULL || list->head == NULL) return;
	ListNode *p = list->head;
	for (int i = 1; i <= list->max_row; i++) {
		for (int j = 1; j <= list->max_col; j++) {
			if (p != NULL && p->row == i && p->col == j) {
				printf("%d ", p->data);
				p = p->link;
			}
			else {
				printf("%d ", 0);
			}
		}
		printf("\n");
	}
}

int main() {
	ListType *p = (ListType *)malloc(sizeof(ListType));
	p->head = NULL;
	p->max_col = 0;
	p->max_row = 0;
	add(p, 3, 4, 2);
	add(p, 2, 1, 3);
	add(p, 3, 5, 2);
	display(p);
	clear(p);
	free(p);
	return 0;
}
```
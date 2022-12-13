노드 기반의 자료구조에 대해서 알아보겠습니다.

## 1. 연결 리스트란?
연결 리스트는 배열과 마찬가지로 항목의 리스트를 표현하는 자료 구조입니다. 배열과 다르게 연결 리스트 내 데이터는 연속된 메모리 블록이 아니라 컴퓨터 메모리 전체에 걸쳐 여러 셀이 퍼져 있습니다.

컴퓨터 메모리의 데이터를 **노드(Node)** 라고 부릅니다. 노드가 메모리 내에 인접해 있지 않은데 노드끼리 연결을 할 수 있을까요? 각 노드의 약간 추가 정보, 즉 연결 리스트 내에 다음 노드의 메모리 주소도 포함하고 있으면 됩니다.

다음 노드의 메모리 주소의 포인터를 **링크(Link)** 라고 부릅니다.

연결 리스트의 첫 번째 노드를 **헤드(head)**, 마지막 노드를 **테일(tail)** 이라고 부릅니다.
각 노드는 다음 노드의 링크가 들어 있으므로 컴퓨터는 각 링크를 따라 전체 리스트를 연결하면 됩니다.

![SinglyLinkedList](https://user-images.githubusercontent.com/68071599/206890267-90865010-dd00-4343-9b95-df0a2d025890.jpg)


## 2. 단일 연결 리스트
**Node**와 **SinglyLinkedList**라는 두 클래스를 구현한다.

```javascript
class Node {
    constructor(value) {
       this.value = value;
       this.next = null;
  }
}

```

```javascript
class SinglyLinkedList {
    constructor() {
        this.head = null;
        this.tail = null;
        this.length = 0;
    }
}
```

### 2.1 연결 리스트 읽기

LinkedList 클래스 내에 get 메서드를 추가 합니다.

1. 노드에 인덱스를 넣고 메서드를 호출합니다.
2. 현재 접근하고 있는 노드를 참조하여 `current_node`라는 변수를 생성합니다. 
3. `current_node`의 인덱스를 기록해 언제 원하는 인덱스 인지 알 수 있어야 합니다. 첫 번째 인덱스는 0입니다.
4. `current_index`가 읽으려는 index보다 작을 때까지 실행 루프를 시작합니다.
5. 루프의 각 패스스루에서 리스트의 다음 노드에 접근해 그 노드를 새 current_node로 만듭니다.
6. current_index도 1씩 증가합니다.
7. 각 패스스루가 끝날 때마다 리스트 끝에 도달했는지 확인해 읽으려는 인덱스가 리스트에 없으면 null를 반환합니다.
8. 리스트 마지막 노드에는 next_node가 할당 되지 않으므로 마지막 노드 next_node는 실제 null이고 따라서 코드가 올바르게 동작합니다.


```javascript
function get(index) {
    if(index < 0 || index >= this.length) return null;
    let current_node = this.head;
    let current_index = 0;
    while(current_index < index) {
      current_node = this.next;
      current_index++;
    }
    return current_node;
}


```


## 3. 이중 연결 리스트
**Node**와 **DoublyLinkedList**라는 두 클래스를 구현한다.
```javascript
class Node {
  constructor(value) {
     this.value = null;
     this.next = null;
     this.prev = null;
  }
}

class DoubleyLinkedList {
   constructor() {
     this.head = null;
     this.tail = null;
     this.length = 0;
  }
}

```

![doubleLinkedLists](https://user-images.githubusercontent.com/68071599/207394352-69a570ea-11fb-4382-8b45-d8a6d6a582cb.jpg)



## Reference
[JavaScript Data Structures: Singly Linked List: Setup](https://dev.to/miku86/javascript-data-structures-singly-linked-list-setup-4950)  
[JavaScript Data Structures: Doubly Linked List: Setup](https://dev.to/miku86/javascript-data-structures-doubly-linked-list-intro-and-setup-275b)
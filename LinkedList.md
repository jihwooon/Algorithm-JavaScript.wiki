노드 기반의 자료구조에 대해서 알아보겠습니다.

## 1. 연결 리스트란?
연결 리스트는 배열과 마찬가지로 항목의 리스트를 표현하는 자료 구조입니다.
배열과 다르게 연결 리스트 내 데이터는 연속된 메모리 블록이 아니라 컴퓨터 메모리 전체에 걸쳐 여러 셀이 퍼져 있습니다.

컴퓨터 메모리의 데이터를 **노드(Node)** 라고 부릅니다.
노드가 메모리 내에 인접해 있지 않은데 노드끼리 연결을 할 수 있을까요?
각 노드의 약간의 추가 정보, 즉 연결 리스트 내에 다음 노드의 메모리 주소도 포함하고 있으면 됩니다.

다음 노드의 메모리 주소의 포인터를 **링크(Link)** 라고 부릅니다. 

연결 리스트의 첫 번째 노드를 **헤드(head)**, 마지막 노드를 **테일(tail)** 이라고 부릅니다.

각 노드는 다음 노드의 링크가 들어 있으므로 컴퓨터는 각 링크를 따라 전체 리스트를 연결하면 됩니다.
![SinglyLinkedList](https://user-images.githubusercontent.com/68071599/206890267-90865010-dd00-4343-9b95-df0a2d025890.jpg)


## 2. 단일 연결 리스트
**Node**와 **LinkedList**라는 두 클래스를 구현한다.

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



## 3. 이중 연결 리스트
 


## Reference
[JavaScript Data Structures: Singly Linked List: Setup](https://dev.to/miku86/javascript-data-structures-singly-linked-list-setup-4950)  
[JavaScript Data Structures: Singly Linked List: Unshift](https://dev.to/miku86/javascript-data-structures-singly-linked-list-unshift-97b)
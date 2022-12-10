정렬 알고리즘에서 선택 정렬, 버블 정렬, 삽입 정렬은 기본으로 사용합니다. 이 중 선택 정렬에 대해서 알아보겠습니다.

## 1. 선택 정렬이란? 

> In [computer science](https://en.wikipedia.org/wiki/Computer_science), selection sort is an [in-place](https://en.wikipedia.org/wiki/In-place_algorithm) [comparison](https://en.wikipedia.org/wiki/Comparison_sort) [sorting algorithm](https://en.wikipedia.org/wiki/Sorting_algorithm). It has an [O](https://en.wikipedia.org/wiki/Big_O_notation)(n2) [time complexity](https://en.wikipedia.org/wiki/Time_complexity), which makes it inefficient on large lists, and generally performs worse than the similar [insertion sort](https://en.wikipedia.org/wiki/Insertion_sort). Selection sort is noted for its simplicity and has performance advantages over more complicated algorithms in certain situations, particularly where [auxiliary memory](https://en.wikipedia.org/wiki/Auxiliary_memory) is limited.

선택 정렬은 배열 내에 최솟값을 찾아 최솟값보다 작은 수를 비교해 교환을 하는 알고리즘입니다.
배열에 맨 왼쪽부터 오른쪽으로 확인하면서 최솟값을 결정합니다. 현재 가장 작은 값을 기록해서 현재 값보다 작은 값을 비교해 그 값을 대체합니다.



## 2. 선택 정렬 의사 코드
* 배열의 왼쪽부터 오른쪽 방향으로 확인하면서 최솟값을 결정합니다.
* 한 차례씩 이동하면서 가장 작은 값을 저장합니다.
* 변수에 들어 있는 값보다 작은 값이 들어 있으면 변수가 새 인덱스로 값이 대체됩니다.
* 최솟값이 어느 인덱스에 있는지 알고 있으면 그 인덱스 값과 패스스루를 통해 값을 교환합니다.
* 이 과정을 계속 반복합니다.

## 3. 선택 정렬 구현
``` javascript
function selectSort(arr) {

    for(let i = 0; i < arr.length; i++) {
        let min = i;
        for(let j = i + 1; j < arr.length; j++) {
            if(arr[min] > arr[j]) {
                min = j;
            }
        }
        let temp = arr[i];
        arr[i] = arr[min];
        arr[min] = temp;
    }

    return arr;
}


describe('맨 처음 수를 최소값으로 두고, 다음 수를 비교해 다음 수가 더 작으면', () => {
    it('자리를 교환하며 정렬한다', () => {
      expect(selectSort([37,45 ,29,8])).toStrictEqual([8,29,37,45]);
    });
  });

```

## Reference
[selection sort - wiki](https://ko.wikipedia.org/wiki/%EC%84%A0%ED%83%9D_%EC%A0%95%EB%A0%AC)  
[누구나 자료 구조와 알고리즘](https://www.aladin.co.kr/shop/wproduct.aspx?ItemId=283372520)
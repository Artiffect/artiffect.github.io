---
title: 자바 컬렉션 프레임워크
pubDatetime: 2026-11-30T14:00:00+09:00
description: 배열 대신 컬렉션을 쓰는 이유와 List·Set·Queue·Map으로 나뉜 인터페이스 계층, 대표 구현체의 특징, 순회 중 수정할 때 나는 예외와 불변 컬렉션을 정리합니다.
category: java
tags:
  - java
  - collection
  - data-structure
thumbnail: ./assets/java-collection-framework/thumb.svg
draft: false
---

지난 글에서 다 쓴 객체를 `static` 컬렉션에 넣어 두고 빼지 않으면 GC가 치우지 못해 메모리 누수가 생긴다고 했습니다. 이번에는 그 컬렉션을 보겠습니다. 자바 컬렉션 프레임워크는 객체 여러 개를 담고 꺼내는 자료구조를 `java.util` 패키지에 모아 둔 것으로, Java 1.2부터 지금의 모양을 갖췄습니다.

## 배열의 한계

배열은 만들 때 정한 크기를 바꿀 수 없습니다. `new Member[10]`으로 만든 배열에 열한 번째 회원을 넣으려면 더 큰 배열을 새로 만들어 원소를 옮겨 담아야 합니다. 중간에 원소를 끼우거나 빼려면 뒤쪽 원소를 한 칸씩 직접 밀고 당겨야 하고, 중복을 막거나 정렬을 유지하는 코드도 전부 직접 짜야 합니다.

컬렉션은 이런 일을 대신해 줍니다. `ArrayList`도 안쪽에는 배열이 있지만 자리가 모자라면 약 1.5배 큰 배열을 만들어 알아서 옮깁니다. 기본 생성자로 만들면 첫 원소를 넣을 때 크기 10짜리 배열을 잡습니다. 중복 없이 모으고 싶으면 `HashSet`을, 키로 값을 찾고 싶으면 `HashMap`을 고르면 됩니다.

컬렉션에는 객체만 들어가서 `int`는 `Integer`로 박싱됩니다. 개수가 정해진 숫자를 대량으로 다룰 때는 `int[]`가 메모리도 덜 쓰고 빠릅니다.

## 인터페이스 계층

맨 위의 `Collection` 인터페이스에는 `add`, `remove`, `contains`, `size`처럼 원소 묶음이면 공통으로 가져야 할 메서드가 있고, 그 아래로 `List`, `Set`, `Queue`가 갈라집니다. `List`는 순서가 있고 중복을 허용하며 인덱스로 원소에 접근합니다. `Set`은 같은 원소를 두 번 담지 않습니다. `Queue`는 정해진 규칙에 따라 원소를 꺼내고, 양쪽 끝에서 넣고 뺄 수 있는 `Deque`가 `Queue`를 상속합니다.

`Map`은 키와 값을 쌍으로 저장합니다. `put(key, value)`처럼 메서드 모양부터 달라서 `Collection`을 상속하지 않고 따로 떨어져 있습니다. 대신 `keySet()`, `values()`, `entrySet()`으로 키, 값, 쌍을 컬렉션 형태로 꺼내 볼 수 있습니다.

![Collection 아래에 List, Set, Queue와 Deque가 있고 각각 대표 구현 클래스가 달려 있으며, Map과 그 구현 클래스는 따로 떨어져 있는 계층 그림](./assets/java-collection-framework/hierarchy.svg)

변수는 보통 인터페이스 타입으로 선언합니다.

```java
List<String> names = new ArrayList<>();
```

나중에 구현체를 `LinkedList`로 바꾸더라도 오른쪽만 고치면 되고 `names`를 쓰는 코드는 손대지 않아도 됩니다. 꺾쇠 안의 `String`은 담을 원소의 타입을 정하는 제네릭으로, 다음 글에서 따로 다룹니다.

## List와 Set 구현체

`ArrayList`는 배열 기반이라 `get(i)`가 O(1)이지만 앞이나 중간에 넣고 빼면 뒤쪽 원소를 옮기느라 O(n)이 걸립니다. `LinkedList`는 이중 연결 리스트라 양 끝에서 넣고 빼는 것은 O(1)이고 `get(i)`는 노드를 따라가야 해서 O(n)입니다. 메모리에 연속으로 놓인 배열이 캐시에도 유리해서 대부분은 `ArrayList`를 씁니다.

`HashSet`은 원소의 `hashCode()`로 저장할 자리를 정하고 `equals()`로 같은 원소인지 확인합니다. 추가, 삭제, 포함 여부 확인이 평균 O(1)이지만 순회 순서는 보장하지 않습니다. `LinkedHashSet`은 여기에 연결 리스트를 더해 넣은 순서대로 순회하고, `TreeSet`은 원소를 레드-블랙 트리에 정렬해 두어 연산마다 O(log n)이 듭니다.

## Queue와 Deque 구현체

`ArrayDeque`는 원형 배열로 만든 `Deque`입니다. 앞뒤 양쪽에서 O(1)로 넣고 뺄 수 있어서 큐로도 스택으로도 씁니다. 예전부터 있던 `Stack` 클래스는 `Vector`를 상속해서 호출마다 동기화 비용이 들고, 자바 API 문서도 스택이 필요하면 `Deque` 구현체를 쓰라고 권합니다.

`PriorityQueue`는 넣은 순서와 상관없이 우선순위가 가장 높은 원소부터 꺼냅니다. 기본은 작은 값이 먼저이고 내부는 이진 힙이라 넣고 꺼낼 때 O(log n)이 걸립니다. 힙은 맨 앞 원소가 가장 작다는 것만 보장하므로 5, 1, 4, 2, 3을 넣고 출력하면 `[1, 2, 4, 5, 3]`이 나옵니다. 정렬된 순서로 받으려면 `poll()`로 하나씩 꺼내야 합니다.

## Map 구현체

`HashMap`은 키의 해시값으로 버킷 배열의 자리를 정해 값을 넣습니다. 기본 용량은 16이고, 원소 수가 용량의 0.75배(load factor)를 넘으면 배열을 두 배로 늘려 원소를 다시 배치합니다. 같은 버킷에 모인 키들은 연결 리스트로 이어 두는데, Java 8부터는 한 버킷에 노드가 8개를 넘게 쌓이면 레드-블랙 트리로 바꿔 조회가 O(n)까지 느려지는 것을 막습니다.

`LinkedHashMap`은 넣은 순서를 기억합니다. 생성자에서 `accessOrder`를 `true`로 주면 최근에 조회한 순서를 유지해서 LRU 캐시를 만들 때도 씁니다. `TreeMap`은 키를 정렬해 레드-블랙 트리에 보관하고, `firstKey()`, `ceilingKey()`, `subMap()`처럼 범위를 다루는 메서드를 제공합니다.

![lee, kim, park, choi 순서로 키를 넣었을 때 HashMap은 choi, lee, kim, park, LinkedHashMap은 넣은 순서대로 lee, kim, park, choi, TreeMap은 정렬된 choi, kim, lee, park 순서로 순회하는 그림](./assets/java-collection-framework/map-order.svg)

그림의 `HashMap` 순서는 Java 25에서 실행한 결과이고, 해시값과 배열 크기로 정해지기 때문에 원소가 늘어 배열이 커지면 바뀔 수 있습니다. 순서에 기대는 코드라면 `LinkedHashMap`이나 `TreeMap`을 골라야 합니다. `HashSet`, `LinkedHashSet`, `TreeSet`은 안쪽에서 각각 `HashMap`, `LinkedHashMap`, `TreeMap`을 써서 순서 특성도 같습니다.

## Iterator와 for-each

`Collection`은 `Iterable`을 상속합니다. `Iterable`의 `iterator()`가 돌려주는 `Iterator`에서 `hasNext()`와 `next()`를 번갈아 부르면 원소를 하나씩 꺼낼 수 있습니다. 안쪽이 배열이든 연결 리스트든 트리든 꺼내는 방법은 같습니다.

for-each 문은 컴파일러가 이 `Iterator` 코드로 바꿔 줍니다. `Map`은 `Iterable`이 아니어서 `entrySet()`을 꺼내 순회합니다.

```java file="Loop.java"
for (String name : names) {
    System.out.println(name);
}

// 컴파일러가 바꾼 모양
for (Iterator<String> it = names.iterator(); it.hasNext(); ) {
    String name = it.next();
    System.out.println(name);
}
```

## 순회 중 수정과 ConcurrentModificationException

for-each로 돌면서 같은 컬렉션의 원소를 지우면 예외가 납니다. 이름에 Concurrent가 들어 있지만 스레드 하나에서도 납니다.

```java file="RemoveInLoop.java"
List<String> names = new ArrayList<>(List.of("kim", "lee", "park"));
for (String name : names) {
    if (name.startsWith("k")) {
        names.remove(name); // 다음 반복에서 ConcurrentModificationException
    }
}
```

`ArrayList`는 원소를 넣거나 빼서 구조가 바뀔 때마다 `modCount`라는 수정 횟수를 1씩 올립니다. `Iterator`는 만들어질 때 이 값을 `expectedModCount`에 복사해 두고 `next()`를 부를 때마다 둘을 비교합니다. 반복 도중 `names.remove()`가 `modCount`를 올리면 두 값이 어긋나서 다음 `next()`에서 예외가 납니다.

![첫 next()로 kim을 꺼낸 뒤 names.remove로 kim을 지우면 리스트의 modCount만 0에서 1로 오르고, 다음 next()에서 modCount 1과 expectedModCount 0이 달라 ConcurrentModificationException이 나는 과정](./assets/java-collection-framework/fail-fast.svg)

검사가 없었다면 `lee`가 앞으로 당겨진 탓에 `Iterator`는 `lee`를 건너뛰고 `park`를 꺼냈을 것입니다. 이렇게 조용히 틀린 결과를 내는 대신 바로 실패하는 방식을 fail-fast라고 합니다. 다만 모든 경우를 잡지는 못합니다. 같은 코드에서 `lee`를 지우면 `Iterator`의 위치와 남은 원소 수가 둘 다 2가 되어 `hasNext()`가 `false`를 돌려주고, 예외 없이 `park`를 건너뛴 채 반복이 끝납니다.

순회하면서 지우려면 `Iterator`의 `remove()`를 쓰거나 Java 8에 들어간 `removeIf()`를 씁니다. `Iterator.remove()`는 원소를 지운 뒤 `expectedModCount`도 함께 맞춰 둡니다.

```java
names.removeIf(name -> name.startsWith("k"));
```

## Collections 유틸리티와 불변 컬렉션

`Collections` 클래스에는 `sort()`, `reverse()`, `max()`처럼 컬렉션을 다루는 static 메서드가 모여 있습니다. `Collections.unmodifiableList(list)`가 돌려준 리스트에 `add()`를 하면 `UnsupportedOperationException`이 납니다. 이 리스트는 원본을 감싼 뷰여서 원본에 원소를 추가하면 뷰에서도 보입니다.

Java 9부터는 `List.of()`, `Set.of()`, `Map.of()`로 처음부터 불변인 컬렉션을 만듭니다. 원소를 추가하거나 바꾸려 하면 `UnsupportedOperationException`이 나고, `null`을 넣으면 `NullPointerException`이, `Set.of(1, 1)`처럼 중복을 넣으면 `IllegalArgumentException`이 납니다. 기존 컬렉션을 불변 복사본으로 만들 때는 Java 10에 추가된 `List.copyOf()`를 씁니다.

`ArrayList`와 `HashMap`은 스레드 안전하지 않아서, 여러 스레드가 함께 쓰는 맵에는 `java.util.concurrent` 패키지의 `ConcurrentHashMap`을 씁니다.

## 정리

컬렉션 프레임워크는 배열로 직접 짜야 했던 크기 조절, 중복 제거, 정렬을 자료구조로 묶어 둔 것입니다. `Collection` 아래에 순서와 인덱스가 있는 `List`, 중복이 없는 `Set`, 꺼내는 순서가 정해진 `Queue`와 `Deque`가 있고, 키-값 쌍을 다루는 `Map`은 따로 떨어져 있습니다. 같은 인터페이스라도 배열, 연결 리스트, 해시 테이블, 트리, 힙 중 무엇으로 만들었느냐에 따라 속도와 순회 순서가 달라집니다. 순회 중에 지울 때는 `Iterator.remove()`나 `removeIf()`를 쓰고, 바뀌면 안 되는 값은 `List.of()` 같은 불변 컬렉션으로 만듭니다.

다음 글에서는 `List<String>`의 꺾쇠에 들어가는 제네릭을 보겠습니다.

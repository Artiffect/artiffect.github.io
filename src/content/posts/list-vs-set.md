---
title: List와 Set
pubDatetime: 2026-11-30T12:00:00+09:00
description: List와 Set이 순서와 중복을 다루는 방식, equals와 hashCode로 같은 값을 가려내는 기준, contains 비용 차이와 Java 구현체별 순서, 상황에 맞게 둘 중 하나를 고르는 기준을 정리합니다.
category: algorithm
tags:
  - algorithm
  - data-structure
  - java
thumbnail: ./assets/list-vs-set/thumb.svg
draft: false
---

지난 글에서 배열과 연결 리스트가 메모리에 놓이는 방식과 연산 비용을 비교했습니다. 이번에는 Java 컬렉션에서 가장 많이 쓰는 두 인터페이스인 List와 Set을 비교해 보겠습니다. 둘 다 여러 값을 모아 두는 데 쓰지만 같은 값을 두 번 넣을 수 있는지, 넣은 순서를 기억하는지가 다릅니다.

## 순서와 중복

List는 값을 넣은 순서대로 줄을 세워 둡니다. 값마다 0부터 시작하는 인덱스가 붙어서 `get(2)`로 세 번째 값을 꺼내고 `add(1, "귤")`로 두 번째 자리에 끼워 넣을 수 있습니다. 같은 값을 여러 번 넣으면 넣은 만큼 따로 저장합니다.

Set은 수학의 집합을 옮겨 온 자료구조입니다. 같은 값은 하나만 들어가고, 이미 있는 값을 다시 넣으면 `add`가 `false`를 돌려주고 아무것도 바꾸지 않습니다. 인덱스가 없으니 세 번째 값을 꺼내는 메서드도 없습니다. 값을 꺼내려면 전체를 순회해야 하는데, 어떤 순서로 나오는지는 Set 인터페이스가 정하지 않고 구현체에 맡깁니다.

![딸기, 사과, 바나나, 사과, 귤을 차례로 add하면 List는 0번부터 4번 인덱스에 다섯 값을 모두 저장하고, Set은 두 번째 사과의 add가 false를 돌려주어 네 값만 남는 비교](./assets/list-vs-set/add.svg)

둘 다 `Collection` 인터페이스를 상속해서 `add`, `remove`, `contains`, `size`처럼 이름이 같은 메서드를 갖습니다. 이름은 같아도 `add`의 약속은 다릅니다. List의 `add`는 끝에 값을 붙이고 항상 `true`를 돌려주지만, Set의 `add`는 같은 값이 없을 때만 넣고 그때만 `true`를 돌려줍니다.

## 같은 값을 가려내는 기준

Set이 두 값이 같은지 확인할 때는 객체의 `equals`를 부릅니다. `HashSet`은 그 전에 `hashCode`로 비교할 후보를 좁혀서 해시값이 같은 원소에 대해서만 `equals`를 확인합니다. 그래서 두 메서드는 함께 재정의해야 합니다. `Object` 문서에도 `equals`로 같다고 판단한 두 객체는 `hashCode`가 같아야 한다고 적혀 있습니다.

재정의하지 않으면 `Object`의 기본 구현이 쓰입니다. 기본 `equals`는 두 참조가 같은 객체를 가리킬 때만 `true`이고, 기본 `hashCode`도 객체마다 다른 값이 나오는 것이 보통입니다. 필드 값이 똑같아도 따로 만든 객체는 다른 값으로 취급됩니다.

```java
class Point {
    int x, y;
    Point(int x, int y) { this.x = x; this.y = y; }
}

Set<Point> points = new HashSet<>();
points.add(new Point(1, 2));
points.add(new Point(1, 2));      // true
points.size();                    // 2
points.contains(new Point(1, 2)); // false
```

`equals`만 재정의하고 `hashCode`를 그대로 두어도 크기는 2입니다. 두 객체의 해시값이 다르니 `HashSet`이 `equals`를 부르기 전에 다른 값으로 판단합니다. 두 메서드를 `x`, `y`로 함께 재정의하거나, Java 16부터 쓸 수 있는 record로 `record Point(int x, int y) {}`처럼 선언하면 됩니다. record는 모든 필드를 비교하는 `equals`와 `hashCode`를 컴파일러가 만들어 주므로 두 번째 `add`가 `false`를 돌려주고 크기는 1이 됩니다.

List도 `contains`, `indexOf`, `remove(Object)`에서 `equals`를 씁니다. 위의 `Point`를 `ArrayList`에 넣은 뒤 `contains(new Point(1, 2))`를 불러도 `false`가 나옵니다.

Set에 넣은 객체의 필드를 나중에 바꾸는 것도 피해야 합니다. `HashSet`은 넣을 때의 해시값으로 자리를 정해 두기 때문에 `hashCode` 계산에 쓰이는 필드가 바뀌면 같은 객체로 `contains`를 불러도 엉뚱한 자리를 찾아보고 `false`를 돌려줍니다. Set의 원소는 불변 객체로 두는 편이 안전합니다.

## contains 비용

`ArrayList`의 `contains`는 앞에서부터 `equals`로 하나씩 비교합니다. 찾는 값이 맨 뒤에 있거나 아예 없으면 전부 비교해야 하므로 O(n)입니다. `LinkedList`도 노드를 따라가며 같은 방식으로 비교해서 O(n)입니다.

`TreeSet`은 값을 정렬된 이진 탐색 트리(레드-블랙 트리)에 담습니다. 루트부터 `compareTo`로 크기를 비교해 왼쪽이나 오른쪽 한쪽으로만 내려가고, 트리가 스스로 균형을 맞춰 높이를 log n 수준으로 유지하므로 O(log n)입니다. log₂ 100만이 약 20이라서 원소가 100만 개여도 20번 안팎이면 찾습니다. 레드-블랙 트리의 높이는 최악이어도 2log₂(n+1)을 넘지 않습니다.

`HashSet`은 `hashCode`로 값이 있어야 할 자리를 바로 계산하고 그 자리의 원소하고만 `equals`로 비교합니다. 원소 수와 상관없이 비교가 보통 한두 번에 끝나서 평균 O(1)입니다. 해시값이 한곳에 몰리면 느려질 수 있는데, 그 이유는 해시 테이블 구조를 봐야 알 수 있습니다.

![원소 7개에서 귤을 찾을 때 ArrayList는 앞에서부터 equals를 7번 부르고, TreeSet은 바나나와 비교한 뒤 왼쪽으로 내려가 2번 만에 찾고, HashSet은 hashCode로 자리를 계산해 equals 한 번으로 확인하는 비교](./assets/list-vs-set/contains.svg)

## Java 구현체와 순서

List 구현체인 `ArrayList`와 `LinkedList`는 둘 다 넣은 순서를 그대로 유지합니다. 둘의 차이는 지난 글에서 본 동적 배열과 이중 연결 리스트의 차이입니다.

`HashSet`은 내부에 `HashMap`을 두고 원소를 키로 저장합니다. 순회하면 내부 배열에 자리 잡은 순서대로 나오는데, 이 자리는 해시값으로 정해지므로 넣은 순서와 관계가 없습니다. 원소가 늘어 내부 배열이 커지면 원소들이 자리를 옮기면서 순서가 바뀌기도 합니다. 출력 순서가 매번 같아 보여도 그 순서에 기대는 코드는 쓰지 않아야 합니다.

`LinkedHashSet`은 `HashSet`에 이중 연결 리스트를 더해 넣은 순서를 기억합니다. 이미 있는 값을 다시 넣어도 처음 자리가 유지됩니다. 원소마다 앞뒤 원소를 가리키는 참조 두 개를 더 들고 있어서 메모리는 조금 더 씁니다.

`TreeSet`은 항상 정렬된 순서로 순회합니다. 문자열은 유니코드 순서로 비교해서 한글은 가나다순이 됩니다. 생성자에 `Comparator`를 넘겨 기준을 바꿀 수 있고, 정렬 순서가 있으니 `first()`, `last()`, `ceiling(x)`(x 이상인 가장 작은 값), `headSet(x)`(x보다 작은 값들) 같은 메서드도 제공합니다. 같은 값인지는 `equals` 대신 `compareTo`(또는 `Comparator`의 `compare`)가 0인지로 판단합니다. `String.CASE_INSENSITIVE_ORDER`로 만든 `TreeSet`에 `"Apple"`을 넣은 뒤 `"apple"`을 넣으면 `false`가 나오고 `"Apple"` 하나만 남습니다.

![딸기, 사과, 바나나, 사과, 귤을 넣으면 ArrayList는 다섯 개를 그대로, LinkedHashSet은 사과를 한 번만 넣은 순서로, HashSet은 귤, 사과, 바나나, 딸기로, TreeSet은 귤, 딸기, 바나나, 사과의 가나다순으로 순회하는 비교](./assets/list-vs-set/order.svg)

## 중복 제거와 포함 여부 확인

Set을 가장 자주 쓰는 곳은 중복 제거입니다. 원래 순서를 지켜야 한다면 `HashSet` 대신 `LinkedHashSet`을 거칩니다.

```java
List<String> tags = List.of("java", "spring", "java", "jpa", "spring");
List<String> unique = new ArrayList<>(new LinkedHashSet<>(tags));
// [java, spring, jpa]
```

`tags.stream().distinct().toList()`도 처음 나온 순서를 유지하며 중복을 뺍니다. 중복이 있는지만 알면 될 때는 `add`의 반환값을 그대로 쓸 수 있습니다. 하나씩 넣다가 `add`가 `false`를 돌려주는 순간이 중복을 처음 만난 순간입니다.

포함 여부를 반복해서 확인할 때는 차이가 더 크게 납니다. 주문 10만 건을 돌면서 차단된 사용자 1만 명의 목록에 있는지 확인한다고 해 보겠습니다.

```java
List<Long> blockedIds = loadBlockedIds(); // 1만 개
for (Order order : orders) {               // 10만 건
    if (blockedIds.contains(order.userId())) {
        order.hold();
    }
}
```

`contains` 한 번에 최대 1만 번을 비교하니 전체로는 최대 10억 번입니다. 반복문 앞에서 `Set<Long> blocked = new HashSet<>(blockedIds);`로 한 번 옮겨 두고 `blocked.contains`를 부르면 Set을 만드는 데 1만 번, 확인하는 데 10만 번 정도로 끝납니다.

## 고르는 기준

순서에 의미가 있거나 같은 값이 여러 번 나올 수 있거나 인덱스로 꺼내야 하면 List를 씁니다. 주문 내역, 채팅 메시지, 순위표가 그렇습니다. 같은 값이 두 번 있으면 안 되거나 들어 있는지를 자주 물어야 하면 Set을 씁니다. 사용자가 가진 권한, 이미 방문한 페이지 ID, 글에 붙은 태그가 그렇습니다.

Set을 쓰기로 했다면 순서가 상관없을 때는 `HashSet`, 넣은 순서대로 보여 줘야 할 때는 `LinkedHashSet`을 고릅니다. 정렬된 상태로 꺼내거나 범위를 조회해야 하면 `TreeSet`을 쓰고, 그 대신 넣기와 찾기가 O(log n)이 되는 것을 받아들입니다.

원소가 수십 개 정도이고 `contains`를 몇 번 부르지 않는다면 `ArrayList`로도 충분합니다. `HashSet`은 원소마다 내부 노드 객체를 하나씩 만들어서 같은 개수를 담아도 `ArrayList`보다 메모리를 더 씁니다. 원소가 많아지거나 반복문 안에서 `contains`를 부르기 시작할 때 Set으로 바꿔도 늦지 않습니다.

## 정리

List는 넣은 순서를 지키고 중복을 허용하며 인덱스로 값을 꺼낼 수 있습니다. Set은 같은 값을 하나만 담고, 순서는 구현체마다 달라서 `HashSet`은 순서를 보장하지 않고 `LinkedHashSet`은 넣은 순서를, `TreeSet`은 정렬 순서를 따릅니다. 같은 값인지는 `equals`와 `hashCode`로 판단하므로 둘을 함께 재정의해야 하고, `TreeSet`은 `compareTo`의 결과를 기준으로 삼습니다. `contains`는 `ArrayList`가 O(n), `TreeSet`이 O(log n), `HashSet`이 평균 O(1)이라서 포함 여부를 자주 확인하거나 중복을 없애야 할 때는 Set이 맞습니다.

다음 글에서는 해시 함수와 해시 테이블을 보겠습니다.

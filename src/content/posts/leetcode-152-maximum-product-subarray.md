---
title: LeetCode 152. Maximum Product Subarray
pubDatetime: 2026-11-30T14:10:00+09:00
description: 곱이 가장 큰 연속 부분 배열을 찾는 LeetCode 152번을, 최대 곱과 함께 최소 곱도 들고 가며 음수를 만나 뒤집히는 경우까지 한 번 순회로 푼 과정을 정리합니다.
category: coding-test
tags:
  - leetcode
  - blind-75
  - java
  - dp
thumbnail: ./assets/leetcode-152-maximum-product-subarray/thumb.svg
draft: false
---

Blind 75 목록에 있는 LeetCode 152번 Maximum Product Subarray를 Java로 풀었습니다. 난이도는 Medium입니다. 지난번에 푼 53번 Maximum Subarray에서 합을 곱으로 바꾼 문제입니다.

## 문제

음수와 0이 섞인 정수 배열 `nums`가 주어집니다. 원소를 1개 이상 포함하는 연속 부분 배열 중에서 곱이 가장 큰 것을 찾아 그 곱을 반환합니다.

예를 들어 `nums = [2, 3, -2, 4]`이면 `[2, 3]`의 곱 6이 가장 큽니다. -2가 끼면 곱이 음수가 되고, 4는 혼자서 4라서 6보다 작습니다.

## 최댓값만 들고 가면 생기는 문제

처음에는 53번의 카데인 알고리즘처럼 "지금 위치에서 끝나는 최대 곱" 하나만 들고 가면 될 것 같았습니다.

```java
curMax = Math.max(num, curMax * num);
```

하지만 곱셈은 음수를 곱하는 순간 크기 순서가 뒤집힙니다. `nums = [-2, 3, -4]`의 답은 세 수를 모두 곱한 24입니다. 그런데 최댓값만 들고 가면 이렇게 됩니다.

- 3에서는 3과 -2 × 3 = -6 중 3을 고르고, -6은 버립니다.
- -4에서는 -4와 3 × -4 = -12 중 -4를 고릅니다.

그 결과 답이 3이 되어 버립니다. 버린 -6이 바로 다음 -4를 만나면 24가 되는 값이었습니다. 가장 작은 음수가 음수를 만나면 가장 큰 양수가 될 수 있습니다.

## 최대 곱과 최소 곱을 함께 들고 가기

그래서 지금 위치에서 끝나는 곱 중 가장 큰 값 `maxProd`와 가장 작은 값 `minProd`를 함께 들고 갑니다. 가운데 값들은 양수를 곱해도 음수를 곱해도 양 끝을 넘을 수 없으니 두 개만 기억하면 됩니다.

다음 칸 `num`에서 나올 수 있는 후보는 세 개입니다.

- **`num`:** 앞을 버리고 `num`부터 새로 시작합니다. 앞이 0이었거나 앞의 곱이 불리할 때입니다.
- **`maxProd * num`:** `num`이 양수일 때 가장 큰 값을 더 키웁니다.
- **`minProd * num`:** `num`이 음수일 때 가장 작은 음수를 가장 큰 양수로 뒤집습니다.

세 후보 중 가장 큰 값이 새 `maxProd`, 가장 작은 값이 새 `minProd`가 됩니다. 답은 지금까지 나온 `maxProd` 중 가장 큰 값입니다.

![nums가 2, -3, -2, 0, 4일 때 위치마다 세 후보와 maxProd, minProd, answer가 바뀌는 표. 인덱스 1에서 minProd가 -6이 되고, 인덱스 2에서 -6과 -2를 곱한 12가 maxProd가 되며, 0을 지난 뒤에는 4부터 새로 시작해도 answer는 12로 남습니다](./assets/leetcode-152-maximum-product-subarray/minmax.svg)

```java file="P0152_MaximumProductSubarray.java"
class P0152_MaximumProductSubarray {
    public int maxProduct(int[] nums) {
        int answer = nums[0];
        int maxProd = nums[0];
        int minProd = nums[0];

        for (int i = 1; i < nums.length; i++) {
            int num = nums[i];
            int p1 = maxProd * num;
            int p2 = minProd * num;

            maxProd = Math.max(num, Math.max(p1, p2));
            minProd = Math.min(num, Math.min(p1, p2));
            answer = Math.max(answer, maxProd);
        }

        return answer;
    }
}
```

## 곱을 먼저 계산해 두는 이유

`p1`과 `p2`는 `maxProd`를 바꾸기 전에 계산해 둡니다. `maxProd`를 먼저 바꾸고 그 값으로 `minProd`를 계산하면, 이전 칸의 최대 곱이 아니라 방금 바꾼 값을 쓰게 되어 계산이 꼬입니다.

0이 나오면 세 후보가 모두 0이 되어 `maxProd`와 `minProd`가 0이 됩니다. 다음 칸에서는 `num` 후보가 이기므로 0 뒤에서 새로 시작하는 것도 따로 처리하지 않아도 됩니다.

## 막혔던 부분

최소 곱을 왜 같이 들고 가야 하는지, 세 후보를 비교하는 흐름을 잡는 데 그림과 설명이 필요했습니다.

`num`이 음수일 때 `maxProd`와 `minProd`를 먼저 바꿔치기(swap)하는 방법도 있습니다. 복잡도는 같지만, 이 방법으로 짜 볼 때 반복을 `i = 0`부터 시작하거나 `if (num > 0)`으로 부등호를 반대로 쓰는 실수를 했습니다. 분기 없이 세 후보를 비교하는 방식이 실수할 곳이 적어서 이쪽으로 풀었습니다.

## 복잡도

- **시간:** O(n)입니다. 배열을 한 번 훑습니다.
- **공간:** O(1)입니다. `maxProd`, `minProd`, `answer` 변수만 씁니다.

## 정리

합에서는 지금까지의 최댓값 하나면 충분했지만, 곱에서는 음수를 곱하면 크기 순서가 뒤집히니 최솟값도 함께 들고 가야 합니다. 매 칸에서 새로 시작, 최대에 곱하기, 최소에 곱하기 세 후보를 비교하면 음수와 0이 섞여도 한 번의 순회로 끝납니다.

## 링크

- [LeetCode 152. Maximum Product Subarray](https://leetcode.com/problems/maximum-product-subarray/)
- [풀이 코드 (GitHub)](https://github.com/Artiffect/leetcode/blob/main/src/array/P0152_MaximumProductSubarray.java)

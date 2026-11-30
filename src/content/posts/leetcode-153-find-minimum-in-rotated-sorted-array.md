---
title: LeetCode 153. Find Minimum in Rotated Sorted Array
pubDatetime: 2026-11-30T20:46:00+09:00
description: 회전된 정렬 배열에서 최솟값을 O(log n)에 찾는 LeetCode 153번을, 가운데 값과 오른쪽 끝 값을 비교해 최솟값이 없는 절반을 버리는 이진 탐색으로 푼 과정을 정리합니다.
category: coding-test
tags:
  - leetcode
  - blind-75
  - java
  - binary-search
thumbnail: ./assets/leetcode-153-find-minimum-in-rotated-sorted-array/thumb.svg
draft: false
---

Blind 75 목록에 있는 LeetCode 153번 Find Minimum in Rotated Sorted Array를 Java로 풀었습니다. 난이도는 Medium입니다.

## 문제

중복 없이 오름차순으로 정렬된 배열을 몇 칸 회전시킨 배열 `nums`가 주어집니다. 이 배열의 최솟값을 O(log n)에 찾아야 합니다.

회전은 뒤쪽 원소를 앞으로 옮기는 것입니다. `[0, 1, 2, 4, 5, 6, 7]`을 4번 회전하면 `[4, 5, 6, 7, 0, 1, 2]`가 되고, 최솟값은 0입니다.

## 처음 떠올린 방법

처음에는 문제를 "회전해서 정렬된 상태로 되돌릴 수 있는지 확인하는 문제"로 잘못 읽고 `Deque`로 회전을 흉내 내는 방법을 떠올렸습니다. 다시 읽어 보니 최솟값만 찾으면 됩니다.

최솟값은 배열을 처음부터 끝까지 훑으면 찾을 수 있지만 O(n)입니다. 이 문제는 O(log n)을 요구하니 한 번 볼 때마다 범위를 절반씩 줄이는 이진 탐색이 필요합니다.

## 오르막 두 개와 절벽 하나

회전된 정렬 배열을 그래프로 그리면 오르막길 두 개 사이에 절벽이 하나 있는 모양입니다. `[4, 5, 6, 7, 0, 1, 2]`에서는 4부터 7까지 오르다가 0으로 떨어지고, 다시 2까지 오릅니다. 최솟값은 절벽 바로 아래에 있습니다.

범위의 가운데 `mid`의 값과 오른쪽 끝 `right`의 값을 비교하면 절벽이 어느 쪽에 있는지 알 수 있습니다.

- **`nums[mid] > nums[right]`:** 가운데에서 오른쪽 끝으로 가는 사이에 값이 작아졌으니, 절벽은 `mid`보다 오른쪽에 있습니다. `mid`는 오른쪽 끝보다 크니 최솟값일 수 없습니다. 그래서 `left = mid + 1`로 왼쪽 절반을 `mid`까지 버립니다.
- **`nums[mid] < nums[right]`:** `mid`부터 `right`까지는 정상적인 오르막입니다. 최솟값은 `mid`이거나 그보다 왼쪽에 있습니다. `mid`가 답일 수 있으니 `right = mid`로 `mid`는 남기고 오른쪽만 버립니다.

![nums가 4, 5, 6, 7, 0, 1, 2일 때 이진 탐색 세 단계. 첫 단계에서 7이 2보다 커서 왼쪽 절반을 버리고, 둘째 단계에서 1이 2보다 작아 오른쪽을 버리고, 셋째 단계에서 0이 1보다 작아 오른쪽을 버린 뒤 left와 right가 0에서 만납니다](./assets/leetcode-153-find-minimum-in-rotated-sorted-array/search.svg)

```java file="P0153_FindMinimumInRotatedSortedArray.java"
class P0153_FindMinimumInRotatedSortedArray {
    public int findMin(int[] nums) {
        int left = 0;
        int right = nums.length - 1;

        while (left < right) {
            int mid = left + (right - left) / 2;

            if (nums[mid] > nums[right]) {
                left = mid + 1;
            } else {
                right = mid;
            }
        }

        return nums[left];
    }
}
```

## 경계 처리

- **반복 조건 `left < right`:** 후보가 한 칸만 남으면(`left == right`) 멈춥니다. 그 칸이 최솟값이므로 `nums[left]`를 반환합니다.
- **`right = mid`:** `mid`를 버리면 안 되는 경우라서 `mid - 1`이 아니라 `mid`로 줄입니다. 반대로 `left`는 `mid`가 답일 수 없을 때만 움직이니 `mid + 1`로 넘어갑니다.
- **`mid` 계산:** `(left + right) / 2`는 두 값이 아주 크면 `int` 범위를 넘을 수 있어서 `left + (right - left) / 2`로 씁니다. 왼쪽 끝에서 남은 거리의 절반만큼 간 자리입니다. 이 문제는 배열 길이가 최대 5,000이라 넘칠 일은 없지만 이진 탐색에서는 이렇게 쓰는 습관을 들였습니다.

## 막혔던 부분

문제를 처음에 잘못 읽은 데다, 이진 탐색 문제를 푼 것이 처음이라 `mid` 계산과 `left = mid + 1`, `right = mid` 경계 처리를 도움을 받아 풀었습니다. 하루 뒤에 아무것도 보지 않고 다시 풀어 볼 생각입니다.

## 복잡도

- **시간:** O(log n)입니다. 한 번 비교할 때마다 범위가 절반으로 줄어듭니다.
- **공간:** O(1)입니다. `left`, `right`, `mid` 변수만 씁니다.

## 정리

정렬이 일부만 깨진 배열에서도 어느 절반에 답이 있는지 판단할 수 있으면 이진 탐색을 쓸 수 있습니다. 이 문제에서는 가운데 값과 오른쪽 끝 값을 비교해 절벽이 있는 쪽만 남기고, `mid`가 답일 수 있는지에 따라 `mid + 1`과 `mid`를 나눠 씁니다.

## 링크

- [LeetCode 153. Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/)
- [풀이 코드 (GitHub)](https://github.com/Artiffect/leetcode/blob/main/src/array/P0153_FindMinimumInRotatedSortedArray.java)

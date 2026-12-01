---
title: LeetCode 242. Valid Anagram
pubDatetime: 2026-12-01T19:08:00+09:00
description: 두 문자열이 애너그램인지 확인하는 LeetCode 242번을 HashMap으로 먼저 풀고, 영어 소문자만 들어온다는 조건을 살려 길이 26짜리 int 배열로 바꾼 과정을 정리합니다.
category: coding-test
tags:
  - leetcode
  - blind-75
  - java
  - counting
thumbnail: ./assets/leetcode-242-valid-anagram/thumb.svg
draft: false
---

Blind 75 목록에 있는 LeetCode 242번 Valid Anagram을 Java로 풀었습니다. 난이도는 Easy입니다.

## 문제

두 문자열 `s`와 `t`가 주어집니다. `t`가 `s`의 글자 순서만 바꾼 애너그램이면 `true`, 아니면 `false`를 반환합니다. 애너그램이 되려면 어떤 글자가 몇 번 나오는지가 두 문자열에서 완전히 같아야 합니다.

예를 들어 `s = "anagram"`, `t = "nagaram"`은 둘 다 a 3개, n·g·r·m 1개씩이라 `true`입니다. `s = "rat"`, `t = "car"`는 `s`에만 t가 있고 `t`에만 c가 있어서 `false`입니다. 문제 조건상 두 문자열은 영어 소문자로만 이루어져 있습니다.

## HashMap으로 글자 수 세기

처음에는 `HashMap`으로 글자마다 나온 횟수를 셌습니다. 문제 끝에 "유니코드 문자가 들어오면 어떻게 하겠느냐"는 추가 질문(Follow-up)이 있어서, 어떤 글자가 와도 되는 방식을 먼저 골랐습니다.

```java
public boolean isAnagramUnicode(String s, String t) {
    if (s.length() != t.length()) {
        return false;
    }

    Map<Character, Integer> map = new HashMap<>();

    for (char c : s.toCharArray()) {
        map.put(c, map.getOrDefault(c, 0) + 1);
    }

    for (char c : t.toCharArray()) {
        int cnt = map.getOrDefault(c, 0);
        if (cnt == 0) {
            return false;
        }
        map.put(c, cnt - 1);
    }

    return true;
}
```

길이가 다르면 애너그램일 수 없으니 바로 `false`를 반환합니다. `s`의 글자 수를 맵에 센 뒤, `t`를 돌면서 하나씩 뺍니다. 빼려는 글자가 맵에 없거나 이미 0이면 `t`에 그 글자가 더 많다는 뜻이라 바로 `false`입니다.

`t`를 다 돈 뒤에 맵에 남은 수가 모두 0인지 다시 확인하지 않아도 됩니다. 두 문자열의 길이가 같으니 더한 횟수와 뺀 횟수가 같고, 빼는 도중에 0 아래로 내려간 글자가 하나도 없었다면 모든 글자가 정확히 0으로 끝난 것입니다.

## int[26] 배열로 바꾸기

이 방법으로 바로 통과했지만, 문제 조건은 영어 소문자뿐이었습니다. 글자 종류가 26개로 정해져 있으면 맵 대신 길이 26짜리 `int` 배열로 셀 수 있습니다. `HashMap<Character, Integer>`는 `char`와 `int`를 객체로 감싸는 오토박싱과 해시 계산이 매번 들어가는데, 배열은 `charAt(i) - 'a'`로 칸 번호를 바로 구하니 그런 비용이 없습니다.

배열에서는 `s`의 글자는 +1, `t`의 같은 위치 글자는 -1을 한 반복문에서 함께 처리합니다. 다 돌고 나서 모든 칸이 0이면 애너그램입니다.

![s가 anagram이고 t가 nagaram이면 a, g, m, n, r 칸이 모두 0으로 끝나 true이고, s가 rat이고 t가 car이면 c 칸이 -1, t 칸이 +1로 남아 false인 두 경우의 count 배열](./assets/leetcode-242-valid-anagram/count.svg)

```java file="P0242_ValidAnagram.java"
public boolean isAnagram(String s, String t) {
    if (s.length() != t.length()) {
        return false;
    }

    int[] count = new int[26];

    for (int i = 0; i < s.length(); i++) {
        count[s.charAt(i) - 'a']++;
        count[t.charAt(i) - 'a']--;
    }

    for (int n : count) {
        if (n != 0) {
            return false;
        }
    }

    return true;
}
```

## 배열과 HashMap 고르는 기준

글자 수를 셀 때는 들어올 수 있는 글자의 종류를 먼저 봅니다.

- **종류가 적고 정해져 있을 때:** 영어 소문자(26개)나 ASCII(128개)처럼 범위가 정해져 있으면 `int[]` 배열을 씁니다. 칸 번호를 계산으로 바로 구하고 오토박싱이 없습니다.
- **종류를 알 수 없을 때:** 유니코드 전체처럼 어떤 글자가 올지 모르면 `HashMap<Character, Integer>`를 씁니다. 나온 글자만 맵에 들어가니 범위가 넓어도 메모리를 낭비하지 않습니다.

## 복잡도

- **시간:** O(n)입니다. 두 방법 모두 문자열을 한 번씩 훑습니다. 배열 방식은 마지막에 26칸을 한 번 더 보지만 상수입니다.
- **공간:** 배열 방식은 크기가 26으로 고정이라 O(1)입니다. HashMap 방식은 서로 다른 글자 수를 k라고 하면 O(k)입니다.

## 정리

애너그램 판별은 글자별 개수를 세서 비교하는 문제입니다. 글자 종류가 정해져 있으면 고정 크기 배열에 한쪽은 더하고 한쪽은 빼서 모두 0인지 보면 되고, 종류를 알 수 없으면 HashMap으로 같은 일을 합니다. 통과한 뒤에도 문제 조건을 다시 보면 더 가벼운 자료구조를 고를 수 있습니다.

## 링크

- [LeetCode 242. Valid Anagram](https://leetcode.com/problems/valid-anagram/)
- [풀이 코드 (GitHub)](https://github.com/Artiffect/leetcode/blob/main/src/string/P0242_ValidAnagram.java)

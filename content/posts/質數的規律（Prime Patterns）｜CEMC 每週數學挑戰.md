---
title: "質數的規律（Prime Patterns）｜CEMC 每週數學挑戰"
date: 2026-12-17
draft: false
categories:
  - 數與式
tags:
  - CEMC
  - 質因數分解
description: "加拿大滑鐵盧大學 CEMC 每週數學挑戰，透過數字排列與質因數分解，找出符合指定條件的五位正整數。"
---
![質數的規律（Prime Patterns）](/images/cemc-prime-patterns.png)

- 題目來源：[University of Waterloo – CEMC](https://cemc.uwaterloo.ca/)
- 適用年級：Grades 11/12（相當於台灣高二、高三）
- 數學主題：整數與質因數分解

---

五位正整數共有 90,000 個，其中有些數字滿足以下條件：

- 百位數字為 0。
- 萬位數字與十位數字相同。
- 千位數字與個位數字相同。
- 恰好有五個質因數，且這些質因數皆為奇數，互不重複。

求出所有符合上述條件的五位正整數。

## 五位正整數有幾個？

最小的10000到最大的99999

共有99999-10000+1=90000個

**要算數字與數字間的個數，這招還蠻常用的。**

## 隨便寫一些數字出來試試看!

像是$2\times 3\times5\times7\times11=2310$ 

完了!不夠大!

調大一點!

$2\times5\times7\times11\times13=10010$

符合條件!找到一個囉！但只有一個嗎？

等等！題目要求所有質因數都是奇數，怎麼把 2 也乘進去了？

再試試看！


$3\times5\times7\times11\times13=15015$

上面的嘗試是很好的建立數感的方法唷。

## 能不能將所求假設出來？
$$
\boxed{a}\ \boxed{b}\ \boxed{0}\ \boxed{a}\ \boxed{b}
$$

$$
10000a+1000b+10a+b
$$

$1001\times(10a+b)$

1001這個數字很有趣，它恰好是三個連續質數的乘積

$$1001=7\times11\times13$$

因此，原本的五位數可以改寫成

$$7\times11\times13\times(10a+b)$$

$10a+b$的結果要湊成兩個相異奇質數，且不能包含7、11、13

列個表格吧

|a|b|五個質數連乘積|五位數|
|:--:|:--:|:--:|:--:|
|1|5|$\textcolor{red}{3}\times\textcolor{red}{5}\times7\times11\times13$|15015|
|5|1|$\textcolor{red}{3}\times7\times11\times13\times\textcolor{red}{17}$|51051|
|5|7|$\textcolor{red}{3}\times7\times11\times13\times\textcolor{red}{19}$|57057|
|6|9|$\textcolor{red}{3}\times7\times11\times13\times\textcolor{red}{23}$|69069|
|8|7|$\textcolor{red}{3}\times7\times11\times13\times\textcolor{red}{29}$|87087|
|9|3|$\textcolor{red}{3}\times7\times11\times13\times\textcolor{red}{31}$|93093|
|8|5|$\textcolor{red}{5}\times7\times11\times13\times\textcolor{red}{17}$|85085|
|9|5|$\textcolor{red}{5}\times7\times11\times13\times\textcolor{red}{19}$|95095|

為什麼不用再往下找？

因為排除 7、11、13 之後，如果兩個相異奇質數都不包含 3 或 5，最小的乘積就是

$$17\times19=323>99$$


已經超出 \(10a+b\) 的範圍，所以只需要討論包含 3 或 5 的情況。

因此，符合題意的五位正整數共有 8 個。




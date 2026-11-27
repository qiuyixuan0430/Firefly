---
title: RS码编码与译码基础
published: 2026-11-27
updated: 2026-11-27
description: ''
image: ''
category: ''
tags: []
draft: false
pinned: false
comment: true
author: ''
lang: ''
sourceLink: ''
licenseName: ''
licenseUrl: ''
password: ''
passwordHint: ''
---

# <span style="font-family: Noto Serif SC, Songti SC, SimSun, serif; font-size: 32px">一、RS码简介</span>　

<span style="font-family: Times New Roman, Times, serif; font-size: 18px">　　RS 码全称为 Reed-Solomon Code（里德-所罗门码），它也是一种线性分组码，但它与之前的二进制汉明码存在一个根本区别：汉明码通常以比特为运算单位，而 RS 码以有限域符号为运算单位。</span>

<figure class="firefly-aligned-image" data-align="center"><img src="/uploads/pasted-image-1795788893660.png" alt="" title="" /><figcaption>RS码和汉明码对比</figcaption></figure>

　　<span style="font-family: Times New Roman, Times, serif; font-size: 18px">对于RS（n,p,k,t),$ m$为每个符号所包含的比特数，</span>$n=2^m-1$<span style="font-family: Times New Roman, Times, serif; font-size: 18px">为总码长，p为本源多项式的十进制表示，$k$为原始信息符号数，$t$为最大纠错数量。RS码的最大纠错能力为：</span>

$$
t = \left\lfloor \frac{d_{\min} - 1}{2} \right\rfloor = \left\lfloor \frac{n - k}{2} \right\rfloor
$$

# <span style="font-size: 32px; font-family: Noto Serif SC, Songti SC, SimSun, serif">二、数学基础</span>

<span style="font-family: Noto Serif SC, Songti SC, SimSun, serif; font-size: 18px">　　$GF(2)$（二阶伽罗瓦域）里只有两个元素：0 和 1。 中，生成多项式的所有系数 $a_i, b_j$ 都只能取 0 或 1，他们的加减乘遵循模二运算法则，即异或运算，除法则是多项式的长除运算。特别的，对于所有模二或二元扩域运算，加或减他们自身即为0。</span>

<span style="font-family: Noto Serif SC, Songti SC, SimSun, serif; font-size: 18px">　　只能算单比特（</span><span style="font-family: Noto Serif SC, Songti SC, SimSun, serif; font-size: 18px">`0/1`</span><span style="font-family: Noto Serif SC, Songti SC, SimSun, serif; font-size: 18px">）的 GF(2)，扩展成一个能算 $m$ 比特符号的有限域 GF(2^m)，并让域内的加、减、乘、除结果永远封闭在 $2^m$ 个元素之内。因此我们需要借助3个层层递进的代数概念：</span>

<span style="font-family: Noto Serif SC, Songti SC, SimSun, serif; font-size: 18px">1、不可约多项式：一个$m$阶多项式$p(x)$，若不能被任何1到$m-1$之间的GF(2)多项式整除，则称它为不可约多项式.</span>

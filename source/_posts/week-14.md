---
title: "Week 14: Correctness proofs and estimation"
date: 2026-12-04 10:30
tags: [ch1]
categories: [journal]
---

**Week 14 · 4 December 2026**

Correctness proofs, estimation, and the 01D assignment.

<!-- more -->

## 1. What I worked on

Last week's plan was to finish the remaining parts of section D and write my own complexity estimates before the lecture showed the answer. Covered D2-2-1 正确性的证明 on proving bubble sort is correct, D3-1 and D3-2 封底估算 on back-of-envelope estimation, and completed the 01D 复杂度分析 assignment. That finishes section D.

## 2. What was challenging, and how I handled it

Proving bubble sort is correct (D2-2-1) was different from just analyzing its running time. The proof uses a loop invariant: after k passes, the last k elements are sorted and in their final positions. Each pass moves the largest unsorted element to the right place. I had to think through why the invariant holds after each pass, not just trust the animation.

Back-of-envelope estimation in D3 was about getting rough answers fast: is this algorithm fast enough for the input size? The trick is knowing common benchmarks, like a modern CPU doing about 10^9 simple operations per second, so an O(n²) algorithm on n = 10^5 takes about 10 seconds and is probably too slow.

## 3. How well I ran my own learning

**Self-score: 100**

I wrote my own complexity estimates for the D3 examples before the lecture revealed them, which is what I planned last session. Section D is done, and so are all three assignments so far (01B, 01C, 01D).

## 4. What I'll do differently next session

Start section E on iteration and recursion, the next part of Chapter 1. The first few lectures cover how to convert between iterative and recursive implementations, which connects back to the loop analysis from D2. I want to cover the opening lectures and try writing both versions of the same algorithm side by side.

## Evidence

XuetangX watch history for D2-2-1 正确性的证明, D3-1 封底估算, and D3-2 封底估算. 01D 复杂度分析 assignment completed.

![XuetangX progress showing completed D2-2-1, D3-1, and 01D assignment](/vld/images/week14-progress.png)

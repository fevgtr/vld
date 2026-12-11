---
title: "Week 15: Iteration and recursion"
date: 2026-12-11 10:30
tags: [ch1]
categories: [journal]
---

**Week 15 · 11 December 2026**

Writing the same algorithm as a loop and as a recursive call, and measuring both.

<!-- more -->

## 1. What I worked on

Last week's plan was to start section E on iteration and recursion. I'd already watched all of E1 outside class: E1-1 迭代与递归, E1-2 减而治之 (decrease and conquer), E1-3 递归跟踪 (recursion trace), E1-4 递推方程 (recurrence equations), and E1-5 数组倒置 (reversing an array). So this session I moved on to E2-1 分而治之 (divide and conquer).

## 2. What was challenging, and how I handled it

The lectures give two ways to find the running time of a recursive function. A recursion trace draws every call and adds up the work in each one. A recurrence equation writes the cost in terms of itself, like T(n) = T(n-1) + O(1) for summing an array one element at a time, and then solves it. The trace was easier to picture, but it gets messy once a function calls itself more than once. The recurrence is cleaner, so I solved the array sum one by unrolling it by hand until I saw it came out to O(n), matching what the trace gave.

E1-5 was the side-by-side comparison I wanted from last week. The lecture writes reverse() recursively (swap the two ends, then reverse the middle), then turns it into a loop. Since the recursive call is the last thing the function does, it converts straight into a while loop with the same O(n) cost and no extra stack space.

## 3. How well I ran my own learning

**Self-score: 100**

I kept the habit from Week 13 of working out the complexity before the lecture showed it, and checked my recurrence answer against the trace.

## 4. What I'll do differently next session

Finish E2: E2-1 分而治之, E2-2 on binary recursion for array sum, and E2-3 on the Master Theorem. Splitting a problem in half gives recurrences like T(n) = 2T(n/2) + O(1), which can't be unrolled as easily as the ones in E1, so the Master Theorem is the tool I need next. After that, section F 动态规划 is the last part of Chapter 1.

## Evidence

XuetangX progress for E1-1 to E1-5 (all 100%) and E2-1 started.

![XuetangX Chapter 1 progress: sections A to E](/vld/images/ch1-progress.png)

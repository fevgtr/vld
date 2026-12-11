---
title: "Week 15: Divide and conquer"
date: 2026-12-11 10:30
tags: [ch1]
categories: [journal]
---

**Week 15 · 11 December 2026**

Splitting a problem in half, and working out what that costs.

<!-- more -->

## 1. What I worked on

Last week's plan was to start section E on iteration and recursion. I'd already watched all of E1 outside class: E1-1 迭代与递归, E1-2 减而治之 (decrease and conquer), E1-3 递归跟踪 (recursion trace), E1-4 递推方程 (recurrence equations), and E1-5 数组倒置 (reversing an array). This session I watched E2-1 分而治之 (divide and conquer) and E2-2 二分递归 (binary recursion for summing an array). I also worked on this website: added screenshots of my XuetangX progress and assignment results to the Evidence page, and updated the Course Log to show sections E and F.

## 2. What was challenging, and how I handled it

The lectures give two ways to find the running time of a recursive function. A recursion trace draws every call and adds up the work in each one. A recurrence equation writes the cost in terms of itself, like T(n) = T(n-1) + O(1) for summing an array one element at a time, and then solves it. The trace was easier to picture, but it gets messy once a function calls itself more than once. The recurrence is cleaner, so I solved the array sum one by unrolling it by hand until I saw it came out to O(n), matching what the trace gave.

E1-5 was the side-by-side comparison I wanted from last week. The lecture writes reverse() recursively (swap the two ends, then reverse the middle), then turns it into a loop. Since the recursive call is the last thing the function does, it converts straight into a while loop with the same O(n) cost and no extra stack space.

E2-2 sums an array a different way: split it in half, sum each half recursively, and add the two results. That gives T(n) = 2T(n/2) + O(1). Unrolling it the way I did in E1 didn't work as easily, so I went back to drawing the recursion tree, messy or not: 1 call at the top, then 2, then 4, down to n calls at the bottom. That's about 2n calls in total, so it's still O(n), the same as the one-element-at-a-time version.

## 3. How well I ran my own learning

**Self-score: 100**

I kept the habit from Week 13 of working out the complexity before the lecture showed it, and checked my recurrence answer against the trace.

## 4. What I'll do differently next session

Next is E2-3 on the Master Theorem. Drawing the recursion tree worked for E2-2, but it takes a while, and the Master Theorem gives a general rule for recurrences of the form T(n) = aT(n/b) + f(n). After that, section F 动态规划 is the last part of Chapter 1.

## Evidence

XuetangX progress showing E1-1 to E1-5, E2-1, and E2-2 at 100%.

![XuetangX Chapter 1 progress: sections D and E](/vld/images/ch1-progress-2.png)

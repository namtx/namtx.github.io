---
title: "Backtracking"
date: "2023-01-22"
tags:
  - algorithm
  - leetcode
---

### How to backtrack?
The [[backtracking]] algorithm consists of the following steps:
-   _Choose_: Choose the potential candidate. Here, our potential candidates are all substrings that could be generated from the given string.
-   _Constraint_: Define a constraint that must be satisfied by the chosen candidate. In this case, the constraint is that the string must be a _palindrome_.
-   _Goal_: We must define the goal that determines if have found the required solution and we must backtrack. Here, our goal is achieved if we have reached the end of the string.
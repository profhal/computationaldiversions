---
layout: discussion
title: Prefix Sums
summary: Sometimes the easiest way to add a collection of numbers is to subtract two others.
---

Suppose you keep a record of the number of pizzas you make each Friday evening.

| Week | Pizzas |
|-----:|-------:|
| 1    | 3    |
| 2    | 5    |
| 3    | 4    |
| 4    | 6    |
| 5    | 3    |
| 6    | 5    |
| 7    | 2    |
| 8    | 4    |

How many pizzas did you make during weeks 2 through 6?

$$5 + 4 + 6 + 3 + 5 = 23.$$

How many did you make during weeks 3 through 7?

$$4 + 6 + 3 + 5 + 2 = 20.$$

You may have noticed that you added the same four numbers (4, 6, 3, 5) twice.

Suppose you knew in advance that someone would be asking quite a few questions of this sort. Unfortunately, you have no idea which weeks will be of interest.

What additional information might you record each Friday evening?

## Keeping a Running Total

Suppose that at the end of week 6 you had made a total of 26 pizzas. At the end of week 1 you had made 3.

How many did you make during weeks 2 through 6?

$$26 - 3 = 23.$$

Notice that we didn't need to know how many pizzas you made during any of weeks 2 through 6 individually.

Let's add a column to our table.

| Week | Pizzas | Running Total |
|-----:|-------:|--------------:|
| 0    | —      | 0             |
| 1    | 3      | 3             |
| 2    | 5      | 8             |
| 3    | 4      | 12            |
| 4    | 6      | 18            |
| 5    | 3      | 21            |
| 6    | 5      | 26            |
| 7    | 2      | 28            |
| 8    | 4      | 32            |

We can now answer our second question just as easily. By the end of week 7 we had made 28 pizzas. Of those, 8 were made **before** week 3.

$$28 - 8 = 20.$$

You might be wondering why we included a week 0. How many pizzas did we make during weeks 1 through 5?

## Prefix Sums

The first $k$ terms of a sequence form a *prefix* of that sequence. The sum of those terms is called a *prefix sum*.

Let $a_k$ denote the number of pizzas made during week $k$ and let $P_k$ denote the number made through the end of that week. We begin with $P_0 = 0$. Each Friday we update our running total by computing

$$P_k = P_{k-1} + a_k.$$

Consequently, the number of pizzas made during weeks $i$ through $j$, inclusive, is

$$a_i + a_{i+1} + \cdots + a_j = P_j - P_{i-1}.$$

Why do we subtract $P_{i-1}$ rather than $P_i$? We would like to keep the pizzas we made during week $i$.

## A Matter of Scale

If we were interested in the total for just one range of weeks, we could simply add the corresponding entries in the original table.

Suppose, however, that we have $n$ entries and receive $q$ inquiries. Each inquiry might require us to visit all $n$ entries. In the worst case, we spend $O(nq)$ time answering the inquiries.

We can construct a table of prefix sums in $O(n)$ time using $O(n)$ additional space. Once we know the positions of the first and last entries in a range, we need only two table lookups and a subtraction. With direct access to the table, that takes $O(1)$ time.

If the inquiries supply those positions, constructing the table and answering all $q$ inquiries takes $O(n+q)$ time.

## Something to Consider

Suppose you discover that you made seven pizzas during week 4. Apparently, you forgot to count the one you ate.

Which entries in the running total column need to change?

How would the correction affect the number of pizzas you made during weeks 5 through 8? Can you explain what happens when you subtract the two corrected prefix sums?           

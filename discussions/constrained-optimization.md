---
layout: discussion
title: Constrained Optimization
summary: Finding the best solution when resources are limited.
---

Suppose you operate a small pottery studio that produces coffee mugs and cereal bowls. Each item requires a certain amount of clay and glaze and generates a certain amount of revenue.

| Item        | Clay | Glaze | Revenue |
|-------------|-----:|------:|--------:|
| Coffee Mug  | 3    | 1     | 10      |
| Cereal Bowl | 2    | 2     | 9       |

You have 12 units of clay and 8 units of glaze available.

How many mugs and bowls should you produce to maximize your revenue?

## A Greedy Approach

Since coffee mugs generate more revenue than cereal bowls, you might decide to produce as many coffee mugs as possible before turning your attention to cereal bowls. You have sufficient resources to produce four coffee mugs. Unfortunately, doing so exhausts your supply of clay. Your total revenue is 40.

But can you do better?

## A Mathematical Model

Let $x$ represent the number of coffee mugs you produce and $y$ represent the number of cereal bowls. Your total revenue, $R,$ is given by

$$R(x,y) = 10x + 9y.$$

We refer to this function as the *objective function*. In this particular problem, our objective is to maximize its value. Unfortunately, our resources are limited.

Since each coffee mug requires three units of clay and each cereal bowl requires two units of clay, we have

$$3x + 2y \leq 12.$$

Similarly, our limited supply of glaze requires that

$$x + 2y \leq 8.$$

We refer to these inequalities as *constraints*.

Furthermore, we cannot produce a negative number of items or a fraction of an item. Consequently,

$$x,y \in \mathbb{Z}^{+}.$$

Any assignment of values to our variables that satisfies all of the constraints is called a *feasible solution*. A feasible solution that maximizes our objective function is called an *optimal solution*.


## Exploring the Possibilities

Suppose we consider each product independently. If we devoted our entire inventory to the production of coffee mugs, we could produce at most four coffee mugs. Similarly, if we devoted our entire inventory to the production of cereal bowls, we could produce at most four cereal bowls.

Consequently, we have established upper bounds on the values of our variables.

$$0 \leq x \leq 4$$

$$0 \leq y \leq 4$$

Since each variable can assume one of five integer values, there are only 25 combinations of values for $x$ and $y$ that we need to consider. Notice that we have established these bounds without considering the competition between products for shared resources.

The following table gives the revenue associated with each combination. A dash indicates that the combination violates at least one constraint.

| Mugs \ Bowls | 0  | 1  | 2  | 3      | 4  |
|-------------:|---:|---:|---:|-------:|---:|
| 0            | 0  | 9  | 18 | 27     | 36 |
| 1            | 10 | 19 | 28 | 37     | —  |
| 2            | 20 | 29 | 38 | **47** | —  |
| 3            | 30 | 39 | —  | —      | —  |
| 4            | 40 | —  | —  | —      | —  |

Producing two coffee mugs and three cereal bowls generates a maximum revenue of 47. Our greedy approach failed to produce an optimal solution.


## A Matter of Scale

Enumerating 25 possibilities is certainly manageable. But suppose our pottery studio produces ten different items, each of which can be produced in quantities ranging from zero to four.

We now have

$$5^{10} = 9,765,625$$

possible combinations to consider before accounting for our resource constraints.

Adding another ten items brings that number to

$$5^{20} = 95,367,431,640,625.$$

At some point, it becomes worthwhile to consider how our constraints might help us avoid exploring large portions of the search space.

This particular class of optimization problems, in which the objective function and constraints are linear and the variables are restricted to integer values, is known as *integer linear programming*.


## Something to Consider

Suppose we have decided to produce three coffee mugs. Having committed to the production of these mugs, we have only three units of clay and five units of glaze remaining. 

How many cereal bowls can we produce with our remaining resources? At most one. Consequently, having selected a value of three for $x$, we need only consider two possible values for $y$.

$$0 \leq y \leq 1$$

There is no need to consider the remaining three possibilities.

Applying this reasoning to each possible value of $x$ gives us the following table.

| Mugs | Remaining Clay | Remaining Glaze | Maximum Bowls |
|-----:|---------------:|----------------:|--------------:|
| 0    | 12             | 8               | 4             |
| 1    | 9              | 7               | 3             |
| 2    | 6              | 6               | 3             |
| 3    | 3              | 5               | 1             |
| 4    | 0              | 4               | 0             |

We have reduced the number of combinations we need to examine from 25 to 16. More importantly, every combination we examine is feasible.

- What if our pottery studio produced three different products? Four? Twenty?

- Could we apply this same reasoning each time we assign a value to a variable?

- How might we implement such an approach if we didn't know the number of variables until our program was running?
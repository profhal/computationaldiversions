---
layout: discussion
title: Backtracking
summary: Sometimes the best way to move forward is to take a step back.
---

Suppose you have invited four friends, Alice, Bob, Carol, and David, to dinner. You have four chairs arranged in a row and would like to determine a suitable seating arrangement. Unfortunately, Carol and David have recently had a disagreement and would prefer not to sit next to one another.

## Exploring the Possibilities

There are

$$4! = 24$$

possible seating arrangements.

One approach would be to generate all 24 arrangements and eliminate those in which Carol and David occupy adjacent chairs. Alternatively, we could construct a seating arrangement one chair at a time, abandoning an arrangement as soon as we determine that it cannot lead to a suitable solution.

## Taking a Seat

Suppose we begin by seating Alice in the first chair and Bob in the second.

```text
A B _ _
```

We have two remaining guests to seat.

Let's try seating Carol in the third chair.

```text
A B C _
```

Unfortunately, the only remaining guest is David, and seating him in the fourth chair would violate our restriction.

Let's remove Carol and try David instead.

```text
A B D _
```

We encounter precisely the same problem.

We have exhausted all possibilities for the third chair given our current choices for the first two chairs.

Perhaps Bob should sit somewhere else. 

We remove Bob and David, returning to the following arrangement:

```text
A _ _ _
```

This time, let's seat Carol in the second chair.

```text
A C _ _
```

We can now seat Bob in the third chair and David in the fourth.

```text
A C B D
```

We have found a suitable seating arrangement.


## Backtracking

The technique we have just employed is called *backtracking*.

The general approach is relatively straightforward.

1. Make a choice.
2. Determine whether that choice violates any constraints.
3. If the choice is acceptable, continue constructing
   the solution.
4. If the choice cannot lead to a solution, undo the
   choice and explore another possibility.

Notice that the problem of seating the remaining guests is essentially a smaller version of the original problem.

This makes backtracking particularly well suited to a recursive implementation.

## Restoring State

An important aspect of backtracking is ensuring that undoing a choice restores the problem to its previous state.

When we remove Bob from a chair, two things happen.

- The chair becomes available.
- Bob becomes available to be seated elsewhere.

Failing to account for either of these changes could prevent us from discovering a perfectly valid solution.


## Finding the Best Solution

In our dinner party example, we were interested in finding a single suitable seating arrangement. We could instead continue exploring the remaining
possibilities and determine the total number of suitable arrangements.

Alternatively, suppose we could assign a numerical value to each arrangement representing how much our guests would enjoy the evening. We could then use backtracking to explore the possible arrangements, retaining the best solution encountered along the way.

## Something to Consider

Suppose you invite eight guests to dinner and have a list of pairs of guests who would prefer not to sit next to one another.

- At what point in the construction of a seating arrangement can you determine that a particular restriction has been violated?

- How many complete seating arrangements might you avoid examining by recognizing these violations early?
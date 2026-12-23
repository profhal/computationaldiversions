---
layout: discussion
title: Complementary Counting
summary: Sometimes it is easier to count the things we don't want.
---

Sometimes the easiest way to count the things we want is to count the things we don't want.

Suppose we are dealt a five-card hand from a standard deck of 52 playing cards. How many possible hands contain at least one ace?

We could approach this problem by considering four cases.

- Hands containing exactly one ace.
- Hands containing exactly two aces.
- Hands containing exactly three aces.
- Hands containing exactly four aces.

Alternatively, we could observe that every five-card hand belongs to exactly one of two categories.

- Hands containing at least one ace.
- Hands containing no aces.

There are

$$\binom{52}{5} = 2,598,960$$

possible five-card hands.

Since there are 48 cards that are not aces, there are

$$\binom{48}{5} = 1,712,304$$

possible five-card hands containing no aces.

Consequently, the number of five-card hands containing at least one ace is

$$\binom{52}{5} - \binom{48}{5} = 886,656.$$

This technique is called **complementary counting**.

More generally, if $A$ is a subset of a finite set $U$, then

$$|A| = |U| - |U \setminus A|.$$

Complementary counting is particularly useful when it is easier to characterize the objects that fail to satisfy a condition than those that satisfy it.
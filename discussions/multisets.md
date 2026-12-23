---
layout: discussion
title: Multisets
summary: Sometimes knowing what you have isn't enough. You need to know how many you have.
---

Suppose you are playing a game of Bananagrams and have the following collection of letter tiles.

```text
A A A B E N N R S T
```

- Can you construct the word BANANA?

- Can you construct the word BANNER?

- Can you construct the word TENANT?


## Sets

We could represent our collection of letters using a set.

$$S = \{A,B,E,N,R,S,T\}$$

Unfortunately, sets do not preserve information about the number of occurrences of each element. Every letter required to construct each of the three words
is a member of $S$. However, we have insufficient information to determine whether we can construct any of them.


## Multisets

A *multiset* is a generalization of a set that allows an element to occur more than once. The number of occurrences of an element is called its *multiplicity*.

We might represent our collection of tiles using the following table.

| Letter | Multiplicity |
|:------:|-------------:|
| A      | 3            |
| B      | 1            |
| E      | 1            |
| N      | 2            |
| R      | 1            |
| S      | 1            |
| T      | 1            |

We can now compare the multiplicity of each letter in our collection with its multiplicity in each of the proposed words.

| Letter | Available | BANANA | BANNER | TENANT |
|:------:|----------:|-------:|-------:|-------:|
| A      | 3         | 3      | 1      | 1      |
| B      | 1         | 1      | 1      | 0      |
| E      | 1         | 0      | 1      | 1      |
| N      | 2         | 2      | 2      | 2      |
| R      | 1         | 0      | 1      | 0      |
| S      | 1         | 0      | 0      | 0      |
| T      | 1         | 0 |      0      | 2      |

We have sufficient tiles to construct BANANA or BANNER. Unfortunately, TENANT requires two occurrences of the letter T, but we have only one.

## Multiset Containment

Let $m_A(x)$ denote the multiplicity of an element $x$ in a multiset $A$.

We say that a multiset $A$ is a *submultiset* of a multiset $B$ if

$$m_A(x) \leq m_B(x)$$

for every element $x$.

In other words, every element of $A$ must occur at least as many times in $B$ as it does in $A$.


## Representing Multisets

Given a set $S$, we can represent a multiset $A$ using a function

$$m_A : S \rightarrow \mathbb{N}_0$$

where $\mathbb{N}_0$ denotes the set of nonnegative integers.

In our example, the multiplicity function maps each letter of the alphabet to the number of occurrences of that letter in our collection of tiles.

For instance,

$$m_A(\text{A}) = 3$$

$$m_A(\text{B}) = 1$$

$$m_A(\text{C}) = 0$$

This suggests an interesting question. How might we represent a multiset in a computer program?

Some programming languages provide explicit support for multisets. For example, the C++ Standard Library provides a `multiset` container.

```cpp
std::multiset<char> tiles = {
    'A', 'A', 'A', 'B', 'E',
    'N', 'N', 'R', 'S', 'T'
};
```

Alternatively, we could represent the multiplicity function directly using a map.

```cpp
std::map<char, int> tiles = {
    {'A', 3},
    {'B', 1},
    {'E', 1},
    {'N', 2},
    {'R', 1},
    {'S', 1},
    {'T', 1}
};
```

In this representation, we adopt the convention that any letter absent from the map has a multiplicity of zero.

These two implementations represent the same mathematical object.

Which representation is preferable depends, in part, on the operations we intend to perform. If we are primarily interested in the multiplicity of individual elements, representing the multiplicity function directly may be particularly convenient.

It is worth distinguishing between a mathematical abstraction and the data structure chosen to represent it.


## Something to Consider

Suppose you have the following collection of tiles.

```text
A A A A A A A B B B N N N N N
```

- How many copies of the word BANANA can you construct
  simultaneously?
- Which letters prevent you from constructing another copy?
- What is the minimum number of additional tiles you would
  need to construct one more copy?
- How might you answer these questions using a multiplicity
  function?
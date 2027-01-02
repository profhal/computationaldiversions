---
layout: problem
title: Return to Sender
summary: The holiday rush has exposed a few shortcomings in the postal service's package tracking system.
---

In an effort to supplement your income during the holiday season, you have accepted a temporary position at a regional postal distribution center. You had anticipated spending your days sorting mail, loading delivery trucks, and occasionally admiring the ingenuity with which people wrap oddly shaped objects. 

Unfortunately, someone mentioned to your supervisor that you know how to write computer programs.

## Part 1 — Special Delivery

Every package arriving at the distribution center is assigned a unique, randomly generated nine-digit tracking number. As packages arrive, their tracking numbers and weights are recorded in an electronic manifest. Packages are recorded in the order in which they arrive.

Each entry in the manifest consists of a tracking number followed by the weight of the corresponding package in ounces. The two values are separated by a single space. Consider the following manifest:

```text
483729156 32
172839405 16
926481753 48
384756291 12
615293847 64
294817365 24
738192654 36
561928374 20
819273645 80
427183956 28
```

A few notes on the manifest:

- Tracking numbers are integers in the interval $[100000000,999999999]$.
- Package weights are positive integers.
- Tracking numbers are unique within a manifest.
- The manifest is always supplied in arrival order.

Your supervisor has received an inquiry regarding a package and would like to know how much it weighs. She provides you with the following tracking number.

```text
294817365
```

A quick inspection of the manifest reveals that the package in question weighs **24** ounces. Your supervisor is impressed with the speed at which you were able to locate the requested information.

### Your Task

Given a package manifest and a tracking number, determine the weight, in ounces, of the corresponding package.

The manifest and the tracking number are separated by a single blank line.

You may assume that the requested tracking number appears in the manifest.

[Sample Input](part01-sample.txt)<br/>
[Puzzle Input](part01-puzzle.txt)

<details>
  <summary>Reveal Puzzle Answer</summary>
  <p>760</p>
</details>


## Part 2 — Where's My Package?

Your supervisor returns the following morning with another tracking number. You locate the package and tell her how much it weighs.

"Wonderful," she says. "That takes care of the first one."

Apparently, word has gotten around. 

Each customer inquiry contains a single tracking number. Your supervisor would like the weight of the corresponding package entered on each inquiry form. To check her work, she also wants the sum of all the weights entered on the forms.

Consider the manifest from Part I and the following inquiries.

```text
294817365
819273645
172839405
294817365
427183956
```

It seems that one customer is particularly anxious about the whereabouts of a package.

| Tracking Number | Weight (oz) |
|----------------:|------------:|
| 294817365       |          24 |
| 819273645       |          80 |
| 172839405       |          16 |
| 294817365       |          24 |
| 427183956       |          28 |

The package weighing 24 ounces appears on two inquiry forms, so its weight contributes twice to the total of **172** ounces.

### Your Task

Given a package manifest and a list of inquiries, determine the sum of the package weights, in ounces, over all inquiries.

The manifest and the list of inquiries are separated by a single blank line. Each subsequent line contains one tracking number. Every requested tracking number appears in the manifest.

[Sample Input](part02-sample.txt)<br/>
[Puzzle Input](part02-puzzle.txt)

<details>
  <summary>Reveal Puzzle Answer</summary>
  <p>56089151</p>
</details>


## Part 3 — Lost in Transit

Your supervisor drops a soggy envelope on your desk.

“Good news,” she says. “We found the missing inquiries.”

You wait for the bad news. She hands you a pair of rubber gloves.

Water has damaged several of the forms. For each inquiry, the postal inspectors have supplied the smallest and largest possible tracking numbers. They'd like to know how many packages they'll need to investigate.

A package is a candidate if its tracking number falls between the two numbers, **including both endpoints**. Either endpoint may be absent from the manifest.

Consider the manifest from Part I and the following inquiries.

```
294817365 483729156
427183956 600000000
700000000 710000000
819273645 819273645
```

The first inquiry has four candidates.

```text
294817365
384756291
427183956
483729156
```

Two of those packages also appear among the candidates for the second inquiry. The inspectors maintain a separate file for each inquiry, so each of those packages counts again.

| Inquiry | Candidates |
|--------:|-----------:|
| 1       | 4          |
| 2       | 3          |
| 3       | 0          |
| 4       | 1          |

The third inquiry has no matches. On the fourth form, the entire tracking number survived.

The inspectors have **8** candidates to investigate across the four inquiries.

### Your Task

For each inquiry, count the packages whose tracking numbers fall within the specified range. Report the sum of these counts.

A single blank line separates the manifest from the inquiries. Each subsequent line contains a lower bound followed by an upper bound, separated by a single space. The lower bound is always less than or equal to the upper bound.

[Sample Input](part03-sample.txt)<br/>
[Puzzle Input](part03-puzzle.txt)

<details>
  <summary>Reveal Puzzle Answer</summary>
  <p>16632695583</p>
</details>


## Part 4 — Handle with Care

You hand your supervisor the package counts. She studies the first inquiry.

“Four packages. I can carry those.” She gets as far as the door. “How much do they weigh?”

The postal inspectors want to know whether they'll need a cart when they collect the candidates for each inquiry. Your supervisor would like you to add a column to your report.

Consider the first inquiry from Part 3:

```text
294817365 483729156
```

The four candidate packages have a combined weight of 96 ounces.

| Tracking Number | Weight (oz) |
|----------------:|------------:|
| 294817365       | 24          |
| 384756291       | 12          |
| 427183956       | 28          |
| 483729156       | 32          |

Here is the revised report for all four inquiries:

| Inquiry | Candidates | Combined Weight (oz) |
|--------:|-----------:|---------------------:|
| 1       | 4          | 96                   |
| 2       | 3          | 80                   |
| 3       | 0          | 0                    |
| 4       | 1          | 80                   |

The packages weighing 28 (id: 427183956) and 32 (id: 483729156) ounces appear in both of the first two inquiries. Their weights contribute to both totals.

The sum of the new column is **256** ounces.

<details>
  <summary>Hint</summary>
  <p>
    Consider using <a href="../discussions/prefix-sums.html">prefix sums</a>.
  </p>
</details>


### Your Task

For each inquiry, determine the combined weight of all packages whose tracking numbers fall within the specified range, including both endpoints. An inquiry with no matching packages contributes zero.

Report the sum of these weights, in ounces, across all inquiries. Count a package's weight once for each inquiry it satisfies.

This problem uses the same input files as in Part 3, but here they are for convenience:

[Sample Input](part04-sample.txt)<br/>
[Puzzle Input](part04-puzzle.txt)

<details>
  <summary>Reveal Puzzle Answer</summary>
  <p>9325142623388</p>
</details>


## Part 5 — Pushing the Envelope<br/><span style="color:#AA0000">[IN DEVELOPMENT]</span>

Your supervisor finds you on the loading dock.

“I thought you might like to help load the trucks.”

At last. This is the job you applied for.

“How big do you think they need to be?”

The distribution center is renting a fleet of identical trucks to return all the packages on the manifest to their senders. The rental company charges more for trucks with a higher weight capacity. Your supervisor has already reserved the trucks. She has until noon to tell the company which size to send.

The automated sorting system delivers packages to the loading dock in ascending order of tracking number. There's only room for one truck at the dock. Once a truck leaves, it can't return for more packages.

You may send a truck on its way before it's full, but you may never set a package aside for a later truck. Every package must travel on exactly one truck, and no truck may carry more than its capacity. You may leave trucks unused.

Suppose your supervisor has reserved three trucks. Here is one way to load the packages from Part 1, in the order they arrive at the dock.

| Truck | Package weights (oz) | Load (oz) |
|:-----:|:---------------------|----------:|
| 1     | 16, 24, 12, 28, 32   | 112       |
| 2     | 20, 64, 36           | 120       |
| 3     | 80, 48               | 128       |

All three trucks can carry their loads if each has a capacity of 128 ounces. Could you get by with smaller trucks?

With a capacity below 128 ounces, the last two packages would have to travel on separate trucks. The final truck would carry only the 48-ounce package, leaving 312 ounces for the first two trucks. That's more than they could carry.

The smallest possible capacity is therefore **128** ounces per truck.

### Your Task

Given a package manifest and the number of available trucks, determine the smallest whole number of ounces each truck must be able to carry to transport all the packages in ascending order of tracking number.

A single blank line separates the manifest from a positive integer giving the number of available trucks.

[Sample Input](part05-sample.txt)<br/>
[Puzzle Input](part05-puzzle.txt)

<details>
  <summary>Reveal Puzzle Answer</summary>
  <p><em>TBD</em></p>
</details>


---

Your supervisor offers you a permanent position.

You ask if you can have a few days to think it over.

“Of course,” she says. “I'll send you the paperwork.”

You give her your email address.
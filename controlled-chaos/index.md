---
layout: problem
title: Controlled Chaos
summary: Hundreds of aircraft, thousands of passengers, and a rather important question about personal space.
---

You have recently accepted a position as a software developer
with the Federal Agency for Airspace Management (FAAM).

Congratulations!

Your first assignment is to develop a prototype for a new air traffic monitoring system. The agency is particularly interested in identifying when aircraft are flying too close together.

FAAM has provided you with a collection of radar images.

## Part 1 — Keep Your Distance

A radar image consists of a rectangular grid of characters. Each character represents a location within a region of monitored airspace.

A period (`.`) represents an unoccupied location. Any printable, non-whitespace character other than a period represents an aircraft.

Consider the following radar image.

```text
....................
..A...B.............
....................
....................
......C...D.........
....................
....................
..............E.....
....................
....................
```

The horizontal and vertical distances between adjacent grid locations are each one nautical mile. 

FAAM considers two aircraft to be in **conflict** if the Euclidean distance between them is less than five nautical miles. For example, aircraft A and B are separated by four nautical miles and are therefore in conflict.

Aircraft A and C are separated by

$$
\sqrt{4^2 + 3^2} = 5
$$

nautical miles and are therefore **not** in conflict.

An aircraft may be in conflict with more than one other aircraft at the same time. The radar image above contains three distinct pairs of aircraft in conflict.

- A and B
- B and C
- C and D


### Your Task

Given a radar image, determine the number of distinct unordered pairs of aircraft in conflict.

[Sample Input](part01-sample.txt)<br/>
[Puzzle Input](part01-puzzle.txt)

<details>
  <summary>Reveal Puzzle Answer</summary>
  <p>29</p>
</details>

---

## Part 2 — Dead Reckoning

Your supervisor at FAAM is pleased with your progress, yet points out that identifying aircraft that are already in conflict is of limited use. It would be more useful to anticipate the conflicts.

FAAM has provided you with two radar images of the same region of airspace taken exactly one minute apart.

For the purposes of your prototype, you may assume the following.

- Each aircraft maintains a constant speed and heading.
- Aircraft move independently of one another.
- Both radar images contain the same set of aircraft.
- No additional aircraft enter the monitored airspace during the period under consideration.
- Aircraft that leave the monitored airspace are no longer of interest to FAAM.
- Multiple aircraft might occupy the same *projected* location. Such aircraft are considered to be in conflict.

Consider the following two radar images.

**9:00 AM**

```text
........................................
..A.....................................
........................................
..................................B.....
........................................
.......C................................
........................................
...............................D........
........................................
........................................
........................................
..................E.....................
........................................
```

**9:01 AM**

```text
........................................
.........A..............................
........................................
..........................B.............
........................................
.............C..........................
........................................
........................D...............
........................................
...........E............................
........................................
........................................
........................................
```

Comparing the two radar images, we see aircraft A has traveled seven nautical miles east over the course of one minute. During that same period, aircraft E has traveled seven nautical miles west and two nautical miles north.

Assuming each aircraft maintains its current speed and heading, we can predict the following radar image for 9:03 AM:

```text
........................................
.......................A................
........................................
..........B.............................
........................................
.........................C..............
........................................
..........D.............................
........................................
........................................
........................................
........................................
........................................
```

Notice that aircraft E has left the monitored airspace and so no longer of interest to FAAM.

The distance between aircraft A and C is

$$d(A, C) = \sqrt{2^2 + 4^2} = \sqrt{20} \approx 4.47$$

nautical miles and the distance between aircraft B and D is 4 nautical miles.

Thus, there are **two** distinct pairs of aircraft projected to be in conflict at 9:03 AM.

### Your Task

Given two radar images taken one minute apart, determine the number of distinct unordered pairs of aircraft projected to be in conflict exactly three minutes after the first observation.

The two radar images are separated by a single blank line.

[Sample Input](part02-sample.txt)<br/>
[Puzzle Input](part02-puzzle.txt)

<details>
  <summary>Reveal Puzzle Answer</summary>
  <p>20</p>
</details>


---

## Part 3 — An Abundance of Caution

Your supervisor is delighted with your ability to predict conflicts three minutes into the future. Unfortunately, during a demonstration of your software,
one of the air traffic controllers raises a rather uncomfortable question, "What happens during the second minute?"

In the interest of exercising an abundance of caution, FAAM has requested that you modify your software to identify potential conflicts at one-minute intervals throughout the observation period.

Consider the radar images from Part 2. Using the same assumptions regarding aircraft movement, we can predict the following radar image for 9:02 AM.

```text
........................................
................A.......................
........................................
..................B.....................
........................................
...................C....................
........................................
....E............D......................
........................................
........................................
........................................
........................................
........................................
```

At 9:02 AM, there are four distinct pairs of aircraft in conflict.

- A and B
- B and C
- B and D
- C and D

Recall, at 9:03 AM there are two distinct pairs of aircraft in conflict.

- A and C
- B and D

At 9:04, both A and C and B and D remain in conflict. Only A and C remain in conflict as B, D, and E have left the airspace. 

FAAM is interested in identifying pairs of aircraft that require attention, regardless of how many times a particular pair is observed to be in conflict.

Consequently, there are **five** distinct pairs of aircraft projected to be in conflict during the four minutes following the second radar image.

### Your Task

Given two radar images taken one minute apart, determine the number of distinct unordered pairs of aircraft projected to be in conflict at one or more of the following times.

- Two minutes after the first observation.
- Three minutes after the first observation.
- Four minutes after the first observation.
- Five minutes after the first observation.

A pair of aircraft should be counted only once, regardless of the number of times it is projected to be in conflict.

[Sample Input](part03-sample.txt)<br/>
[Puzzle Input](part03-puzzle.txt)

<details>
  <summary>Reveal Puzzle Answer</summary>
  <p>68</p>
</details>

---

## Part 4 — A Higher Calling

The air traffic controller who attended your previous demonstration has returned, and after watching your software identify several potential conflicts, poses a rather uncomfortable question: "Do you know how high those aircraft are flying?"

Apparently, aircraft operate in three-dimensional space.

Fortunately, FAAM maintains a separate record of the altitude of each aircraft operating within the monitored airspace. Each record consists of an aircraft identifier followed by its altitude in feet.

Consider the following altitude records for the aircraft introduced in Part 2.

```text
A 30000
B 34000
C 30000
D 34000
E 32000
```

For the purposes of your prototype, you may assume that each aircraft maintains a constant altitude throughout the observation period.

FAAM has clarified its separation requirements. Two aircraft are considered to be in conflict if both of the following conditions are satisfied:

- Their horizontal separation is less than five nautical miles.
- Their vertical separation is less than 1,000 feet.

Recall that your software identified five distinct pairs
of aircraft potentially in conflict in Part III.

| Aircraft | Vertical Separation (ft) | Conflict |
|:--------:|-------------------------:|:--------:|
| A and B  | 4,000                    | No       |
| A and C  |     0                    | Yes      |
| B and C  | 4,000                    | No       |
| B and D  |     0                    | Yes      |
| C and D  | 4,000                    | No       |

Taking altitude into consideration, only **two** distinct pairs of aircraft are projected to be in conflict.

### Your Task

Given two radar images taken one minute apart and the altitude of each aircraft, determine the number of distinct unordered pairs of aircraft projected to be in conflict at one or more of the following times.

- Two minutes after the first observation.
- Three minutes after the first observation.
- Four minutes after the first observation.
- Five minutes after the first observation.

The two radar images and the collection of altitude records are separated by single blank lines.

[Sample Input](part04-sample.txt)<br/>
[Puzzle Input](part04-puzzle.txt)

<details>
  <summary>Reveal Puzzle Answer</summary>
  <p>10</p>
</details>

---

## Part 5 — Conflict Resolution<br /><span style="color:#AA0000">[IN DEVELOPMENT]</span>

Your software has successfully identified all projected conflicts within the monitored airspace. Your supervisor is pleased. The demonstration appears to be going well.

And then your favorite air traffic controller asks, "Couldn't we just assign the aircraft different altitudes?"

You are beginning to appreciate this particular air traffic controller.

FAAM would like to determine the minimum number of distinct altitudes necessary to eliminate all projected conflicts.

For the purposes of this exercise, you may assume the following.

- Aircraft maintain their original speeds and headings.
- Each aircraft is assigned an altitude prior to entering the monitored airspace.
- Each aircraft maintains its assigned altitude throughout the observation period.
- Distinct assigned altitudes must be separated by at least 1,000 feet.
- Multiple aircraft may be assigned the same altitude.
- Aircraft must be assigned an altitude between 30,000 and 40,000 feet, inclusive.
- All assigned altitudes must be integer multiples of 1,000 feet.
- Each aircraft maintains its assigned altitude throughout the observation period.
- Multiple aircraft may be assigned the same altitude.

Recall that the following pairs of aircraft violate the horizontal separation requirement at some point during the four observations in Part III.

- A and B
- A and C
- B and C
- B and D
- C and D

Consider the following altitude assignments.

| Aircraft | Altitude (ft) |
|:--------:|--------------:|
| A        | 30,000        |
| B        | 31,000        |
| C        | 32,000        |
| D        | 30,000        |
| E        | 30,000        |

Under these assignments, no two aircraft violate both the horizontal and vertical separation requirements at any of the four observation times.

Notice that aircraft A, B, and C each violate the horizontal separation requirement with the other two aircraft at some point during the observation period. Consequently, each must be assigned a different altitude.

It follows that **three** is the minimum number of distinct
altitudes necessary to eliminate all projected conflicts.

### Your Task

Given two radar images taken one minute apart, determine the minimum number of distinct altitudes necessary to eliminate all projected conflicts at two, three, four, and five minutes after the first observation.

Any original altitude assignments may be disregarded.

[Sample Input](part05-sample.txt)<br/>
[Puzzle Input](part05-puzzle.txt)

<details>
  <summary>Reveal Puzzle Answer</summary>
  <p><em>TBD</em></p>
</details>

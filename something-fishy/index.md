---
layout: problem
title: Something Fishy
date: 2026-12-16
summary: Can you predict where a school of fish will be at noon from two morning sonar scans?
---
Bancho wants yellow tang for the lunch special. Dave has two sonar scans of the Blue Hole and one question. Where should he look at noon?

## The morning scans

Each uppercase letter represents one fish. Fish of the same species share a letter. A dot means open water. The first scan was taken at 6 AM and the second at 7 AM.

[Download the example](example.txt)

~~~
.......
.A...A.
.......
...A...
.......
---
.......
..A...A
.......
....A..
.......
~~~

Every hour, each fish moves one cell in one of the eight compass directions. Each species keeps a single heading throughout the day. Crossing an edge brings a fish back on the opposite side. Both coordinates wrap independently.

The two scans have identical dimensions. Each species has exactly one heading consistent with the scans. Fish move independently and may share a cell after 7 AM.

## Your task

Predict the positions of all fish at noon. Number rows and columns from zero starting at the upper left. For each fish compute its row times the map width plus its column. Sum these values, counting every fish even when several share a cell.

For the example, the answer is **41**.

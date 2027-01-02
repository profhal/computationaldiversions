---
published: false
---
## Part 4 — Know Your Customers

Dave has spent the better part of the afternoon determining the most profitable combination of dishes for the evening. Bancho is impressed. 

"Now, how do you propose we convince our customers to order those particular dishes?"

Fortunately, Bancho knows his customers rather well. In fact, given the evening's menu, he can predict the order in which each customer will express a preference for the available dishes.

Consider the following list of customer preferences.

```text
4 2 1
5 1
2 3 4
4 1 2
3 5
1 4
```

Each line represents the preferences of a single customer. Customers arrive at the restaurant in the order in which they appear in the list. Dish identifiers appear in decreasing order of preference. For example, the first customer would prefer dish 4 but would settle for dish 2 or, failing that, dish 1.

Bancho has established the following policies.

- Customers are served in the order in which they arrive.
- Each customer orders exactly one serving of the first dish on their preference list for which sufficient ingredients remain.
- Ingredients are removed from the inventory immediately upon preparation of a dish.
- Customers for whom none of their preferred dishes can be prepared leave the restaurant without placing an order.

Consider the inventory and recipes introduced in Parts 1 and 2. Assume that Bancho begins the evening with his entire inventory available.

The first customer orders dish 4, consuming two fish of species B and two fish of species E. The second customer would prefer dish 5. Unfortunately,
Bancho has insufficient quantities of species G and prepares dish 1 instead.

The evening proceeds as follows.

| Customer | Preferences | Dish Served | Revenue |
|:--------:|:-----------:|:-----------:|--------:|
| 1        | 4, 2, 1     | 4           | 40      |
| 2        | 5, 1        | 1           | 15      |
| 3        | 2, 3, 4     | 2           | 41      |
| 4        | 4, 1, 2     | 1           | 15      |
| 5        | 3, 5        | —           | 0       |
| 6        | 1, 4        | —           | 0       |
|          |             | **Total**   | **111** |      

At the end of the evening, Bancho has generated **111** in revenue.

Dave makes a mental note to spend less time planning tomorrow's menu.

### Your Task

Given a sonar image, a collection of recipes, and an ordered list of customer preferences, determine the total revenue generated during the evening.

The sonar image, collection of recipes, and list of customer preferences are separated by single blank lines.

[Sample Input](part04-sample.txt)<br/>
[Puzzle Input](part04-puzzle.txt)

<details>
  <summary>Reveal Puzzle Answer</summary>
  <p><em>TBD</em></p>
</details>


---

## Part 5 — [The Last Dive](https://www.youtube.com/watch?v=gw7olIjGQYQ)

As Dave prepares to settle into a comfortable chair for a well-deserved rest, Bancho glances at the clock.

"How long does it take you to get to the Blue Hole?"

Dave closes his eyes. There is just enough time for one additional dive before
the restaurant opens for the evening.

Armed with the evening's menu and a remarkably accurate understanding of his customers' preferences, Bancho would like Dave to collect a few additional ingredients.

Unfortunately, there is a limit to the amount of weight Dave can carry.

Dave obtains the following sonar image of a previously unexplored region of the Blue Hole.

```text
....................
....B...............
............C.......
.......G............
....................
..B.............F...
..........E.........
....................
```

Each species of fish has an associated weight, measured in kilograms.

```text
A 2
B 2
C 4
E 3
F 5
G 3
```

Dave's cargo box has a maximum capacity of 8 kilograms. Dave may collect any combination of fish appearing in the sonar image, provided their combined weight does not exceed the capacity of his cargo box. He is under no obligation to fill the cargo box. Any fish collected during this dive will be added to the inventory obtained during his earlier dive.

Bancho will serve his customers according to the policies established in Part 4. 

Consider what would happen if Dave returned with a single fish of species G: Bancho would now have sufficient ingredients to prepare dish 5 for the second customer. Doing so would preserve ingredients that would subsequently allow him to prepare dish 4 for the fourth customer.

| Customer | Preferences | Dish Served | Revenue |
|:--------:|:-----------:|:-----------:|--------:|
| 1        | 4, 2, 1     | 4           | 40      |
| 2        | 5, 1        | 5           | 28      |
| 3        | 2, 3, 4     | 2           | 41      |
| 4        | 4, 1, 2     | 4           | 40      |
| 5        | 3, 5        | —           | 0       |
| 6        | 1, 4        | —           | 0       |
|          |             | **Total**   | **149** |

However, Dave still has room in his cargo box. If Dave were to collect one fish of species G and one fish of species C, their combined weight would be 7 kilograms. The evening would proceed as follows:

| Customer | Preferences | Dish Served | Revenue |
|:--------:|:-----------:|:-----------:|--------:|
| 1        | 4, 2, 1     | 4           | 40      |
| 2        | 5, 1        | 5           | 28      |
| 3        | 2, 3, 4     | 2           | 41      |
| 4        | 4, 1, 2     | 4           | 40      |
| 5        | 3, 5        | 3           | 32      |
| 6        | 1, 4        | —           | 0       |
|          |             | **Total**   | **181** |

As it turns out, **181** is the maximum revenue Bancho can generate given the available fish and the capacity of Dave's cargo box.

<!--
<details>
  <summary>Hint</summary>
  <p>
    Consider using <a href="../discussions/backtracking.html">backtracking</a> to explore the possible contents of Dave's cargo box.
  </p>
</details>
-->

### Your Task

Given the inventory obtained during Dave's first dive, the evening's recipes, the ordered list of customer preferences, a second sonar image, the weight of each species of fish, and the capacity of Dave's cargo box, determine the maximum revenue Bancho can generate during the evening.

The input consists of six sections, each separated by a single blank line.

- The sonar image from Dave's first dive.
- The collection of recipes.
- The ordered list of customer preferences.
- The sonar image from Dave's second dive.
- The weight of each species of fish.
- A single positive integer representing the capacity of Dave's cargo box.

[Sample Input](part05-sample.txt)<br/>
[Puzzle Input](part05-puzzle.txt)

<details>
  <summary>Reveal Puzzle Answer</summary>
  <p><em>TBD</em></p>
</details>

---

The last customer has left the restaurant. The dishes have been washed, the tables have been cleared, and Bancho is pleased with the evening's receipts.

Dave finally sits down.

"Dave?"

"No."

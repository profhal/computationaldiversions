---
layout: problem
title: Something Fishy
summary: Dave has one dive left before dinner. What should he bring back for Bancho?
---

While playing [Dave the Diver](https://store.steampowered.com/app/1868140/DAVE_THE_DIVER/), I found myself wondering about the computational challenges of running a sushi restaurant.

---

Dave leads a rather interesting life. By day, he explores the depths of the Blue Hole, collecting fish and other marine delicacies. By night, he helps manage a sushi restaurant operated by his friend Bancho, a talented and somewhat eccentric sushi chef.

Dave is responsible for procuring the ingredients. Bancho is responsible for transforming those ingredients into culinary masterpieces.

Business has been good. So good, in fact, that keeping track of inventory, planning the evening's menu, and anticipating customer demand have become increasingly difficult.

Fortunately, Dave knows someone who can write a computer program.


## Part 1 — The Catch of the Day

Bancho is experimenting with a new dish that requires two fish of different species. Before committing to a particular recipe, he would like to know how many different pairs of fish he has to choose from.

Dave has recently acquired a rather sophisticated piece of sonar equipment capable of identifying individual species of fish. A *sonar image* consists of a rectangular grid of characters. Each character represents a location within the region surveyed by the sonar equipment:

- A period (`.`) represents open water. 
- An uppercase letter (`A`–`Z`) represents an individual fish. Fish belonging to the same species are represented by the same letter.

Consider the following sonar image.

```text
........................................
...............A........................
...B..........AAA...............C.......
..BBB..........A........................
...B....................................
........................................
..............................EE........
........F.....................EEE.......
.......FF......................E........
........................................
..................G.....................
........................................
```

Assuming Dave catches every fish (multiple dives) appearing in the sonar image, he will return to the restaurant with the following inventory:

| Species   | Quantity |
|:---------:|---------:|
| A         | 5        |
| B         | 5        |
| C         | 1        |
| E         | 6        |
| F         | 3        |
| G         | 1        |
| **Total** | **21**   |

There are 25 ways to select one fish of species A and one fish of species B. Similarly, there are 30 ways to select one fish of species A and one fish of species E.

Two pairs are considered distinct if they differ by at least one individual fish. The order in which the fish are selected is immaterial.

Considering all possible combinations of two different species, Bancho has **172** distinct pairs of fish from which to choose.

<details>
  <summary>Hint</summary>
  <p>Consider <a href="../discussions/complementary-counting.html">
  complementary counting</a>.</p>
</details>


### Your Task

Given a sonar image, determine the number of distinct unordered pairs of individual fish belonging to different species, assuming Dave catches every fish appearing in the image.

[Sample Input](part01-sample.txt)<br/>
[Puzzle Input](part01-puzzle.txt)

<details>
  <summary>Reveal Puzzle Answer</summary>
  <p>6410</p>
</details>


---

## Part 2 — What's on the Menu?

Bancho has spent the afternoon experimenting with recipes and has settled on several dishes for the evening's menu.

Dave, on the other hand, has spent the afternoon catching fish and would very much like to sit down. Before he can do so, Bancho has another question, "How many servings of each dish can I prepare?"

Bancho maintains a collection of recipes in a rather compact format. Each recipe consists of a dish identifier, a list of ingredients, and a selling price.

Consider the following collection of recipes.

```text
1 AAB 15
2 BCE 24
3 AACF 32
4 BBEE 40
5 FGG 28
```

Each occurrence of a letter in the ingredient list represents one fish of the corresponding species. For example, a single serving of dish 1 requires two
fish of species A and one fish of species B. Each serving sells for $15.

Recall that Dave returned from his afternoon dive with the following inventory.

| Species   | Quantity |
|:---------:|---------:|
| A         | 5        |
| B         | 5        |
| C         | 1        |
| E         | 6        |
| F         | 3        |
| G         | 1        |

With five fish of species A and five fish of species B, Bancho can prepare two servings of dish 1. Although he has enough fish of species B to prepare five servings, he has only enough fish of species A to prepare two. Unfortunately, Bancho cannot prepare a single serving of dish 5.

Considering each dish on its own, given today's inventory, we count the number of servings possible:

| Dish | Ingredients | Price | Servings |
|:----:|:-----------:|------:|---------:|
| 1    | AAB         | 15    | 2        |
| 2    | BCE         | 41    | 1        |
| 3    | AACF        | 32    | 1        |
| 4    | BBEE        | 40    | 2        |
| 5    | FGG         | 28    | 0        |

The sum of the individual serving counts is **6**.

<details>
  <summary>Hint</summary>
  <p>
    Consider representing both the inventory and each recipe as <a href="../discussions/multisets.html">multisets</a>.
  </p>
</details>

### Your Task

Given a sonar image and a collection of recipes, determine the maximum number of servings of each dish that Bancho could prepare, assuming the entire inventory is available to each recipe independently.

Report the sum of these individual serving counts.

The sonar image and the collection of recipes are separated by a single blank line.

[Sample Input](part02-sample.txt)<br/>
[Puzzle Input](part02-puzzle.txt)

<details>
  <summary>Reveal Puzzle Answer</summary>
  <p>44</p>
</details>

---

## Part 3 — A Profitable Evening

Dave proudly informs Bancho that he can prepare six servings. Bancho studies the inventory for a moment.

"Dave, how many fish of species C did you catch?"

"One."

"And which of these two dishes were you planning to put it in?"

Dave would still very much like to sit down.

Bancho reminds Dave that once a fish has been used in the preparation of a dish, it is no longer available for the preparation of another dish. Furthermore, Bancho is considerably more interested in the revenue generated from the sale of his dishes than he is in the number of servings he can prepare.

For the purposes of this problem, assume that Bancho can sell every serving he prepares and that he is under no obligation to use his entire inventory.

Consider the inventory and recipes from Part 2. Dave suggests that Bancho begin by preparing as many servings as possible of the most expensive dish on the menu, proceeding to the next most expensive dish as ingredients become unavailable.

Bancho raises an eyebrow. If he did, his revenue would be 121:

| Dish      | Servings | Revenue |
|:---------:|---------:|--------:|
| 2         | 1        | 41      |
| 4         | 2        | 80      |
| **Total** | **3**    | **121** |

He then shows Dave he could generate more revenue with the following selection of dishes:

| Dish      | Servings | Revenue |
|:---------:|---------:|--------:|
| 1         | 1        | 15      |
| 3         | 1        | 32      |
| 4         | 2        | 80      |
| **Total** | **4**    | **127** |

Preparing these dishes would consume the following quantities of fish.

| Species | Available | Consumed | Remaining |
|:-------:|----------:|---------:|----------:|
| A       | 5         | 4        | 1         |
| B       | 5         | 5        | 0         |
| C       | 1         | 1        | 0         |
| E       | 6         | 4        | 2         |
| F       | 3         | 1        | 2         |
| G       | 1         | 0        | 1         |

As it turns out, the maximum revenue Bancho can generate from his current inventory is **127**.

<details>
  <summary>Hint</summary>
  <p>
    Consider this problem as an exercise in
    <a href="../discussions/constrained-optimization.html">constrained optimization</a>.
  </p>
</details>


### Your Task

Given a sonar image and a collection of recipes, determine the maximum revenue Bancho can generate from the sale of dishes prepared using the available inventory.

Each fish may be used at most once.

The input format is identical to that of Part 2.

[Sample Input](part03-sample.txt)<br/>
[Puzzle Input](part03-puzzle.txt)

<details>
  <summary>Reveal Puzzle Answer</summary>
  <p><em>TBD</em></p>
</details>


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

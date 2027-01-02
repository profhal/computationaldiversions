---
layout: problem
title: Battle of the Bands
summary: Three days. Twenty stages. Six data sources. What could possibly go wrong?
---

The inaugural **Woodstack Music Festival** (*A-WOOOOOO*) is just around the corner. Hundreds of bands, thousands of musicians, and tens of thousands of music enthusiasts will descend upon a previously quiet stretch of farmland for three days of music, food, and questionable personal hygiene.

In an effort to ensure that everything runs smoothly, the festival organizers have contracted with several companies to manage various aspects of the event. 

Each company has developed a sophisticated information system to meet its contractual obligations. Unfortunately, none of the companies were contractually obligated to speak to one another.

That's where you come in.

## Part 1 — Who's Playing?

The booking agency has provided you with a list of bands scheduled to appear at Woodstack (*A-WOOOOOO*). Each record consists of a unique band identifier followed by the name of the band.

```text
A104 The Algorithmics
A217 Undefined Behavior
A308 The Traveling Salesmen
A412 Stack Overflow
A526 The Off-by-Ones
```

The production company has provided you with a performance
schedule. Each record consists of a unique performance
identifier, a band identifier, a stage identifier, the day
of the festival, a starting time, and an ending time.

```text
P301 A104 S02 1 1400 1500
P302 A217 S01 1 1430 1600
P303 A308 S03 1 1500 1630
P304 A412 S02 1 1530 1700
P305 A104 S01 2 1300 1430
P306 A526 S03 2 1400 1500
P307 A217 S02 3 1800 2000
P308 A412 S01 3 1900 2030
```

For example, performance P301 has The Algorithmics playing on Stage 2 on Day 1 from 2:00pm-3:00pm.

All times are expressed using a 24-hour clock in HHMM format. All performances begin and end on the same day. Also, some bands seem to be considerably more popular than others and have been asked to perform on multiple occasions.

The festival organizers wonder how many minutes of stage time have been allocated to each band and determine the following:

| Band                    | Performances | Minutes |
|:------------------------|-------------:|--------:|
| The Algorithmics        | 2            | 150     |
| Undefined Behavior      | 2            | 210     |
| The Traveling Salesmen  | 1            | 90      |
| Stack Overflow          | 2            | 180     |
| The Off-by-Ones         | 1            | 60      |

Note that Undefined Behavior has been allocated the greatest amount of stage time, a total of **210 minutes**.

### Your Task

Given the list of bands and the performance schedule, determine the name of the band that has been allocated the greatest number of minutes of stage time.

You may assume that every band identifier appearing in the performance schedule appears in the list of bands and that exactly one band has been allocated the greatest number of minutes.

The two collections of records are separated by a single blank line.

[Sample Input](part01-sample.txt)<br/>
[Puzzle Input](part01-puzzle.txt)

<details>
  <summary>Reveal Puzzle Answer</summary>
  <p>Sunday Blues</p>
</details>

---

## Part 2 — Standing Room Only

Upon reviewing your report, the manager of The Traveling Salesmen is somewhat upset. "Undefined Behavior gets three and a half hours of stage time and we get ninety minutes?"

One of the organizers of Woodstack (A-WOOOOOO!) attempts to explain that not all stages are created equal.

"You're playing the main stage."

Apparently, the amount of time a band spends on stage is only part of the story.

The company responsible for constructing the venues has provided you with an additional collection of records. Each record consists of a unique stage identifier followed by the maximum number of people the venue can accommodate.

```text
S01 12000
S02 8500
S03 25000
```

The festival organizers would like to introduce a new measure of exposure called the *audience-minute*.

One audience-minute represents one person attending a performance for one minute. Consequently, a 60-minute performance attended by 1,000 people generates 60,000 audience-minutes, assuming everyone remains for the duration of the performance.

Of course, the festival hasn't started yet. The organizers are interested in the number of *potential audience-minutes* allocated to each band, assuming that every venue is filled to capacity for the duration of each performance.

Consider the performance schedule from Part 1.

| Performance | Band                   | Stage | Minutes | Capacity | Potential Audience-Minutes |
|:-----------:|:-----------------------|:-----:|--------:|---------:|---------------------------:|
| P301        | The Algorithmics       | S02   | 60      | 8,500    | 510,000                    |
| P302        | Undefined Behavior     | S01   | 90      | 12,000   | 1,080,000                  |
| P303        | The Traveling Salesmen | S03   | 90      | 25,000   | 2,250,000                  |
| P304        | Stack Overflow         | S02   | 90      | 8,500    | 765,000                    |
| P305        | The Algorithmics       | S01   | 90      | 12,000   | 1,080,000                  |
| P306        | The Off-by-Ones        | S03   | 60      | 25,000   | 1,500,000                  |
| P307        | Undefined Behavior     | S02   | 120     | 8,500    | 1,020,000                  |
| P308        | Stack Overflow         | S01   | 90      | 12,000   | 1,080,000                  |

Combining the potential audience-minutes for all performances by each band yields the following results.

| Band                   | Minutes | Potential Audience-Minutes |
|:-----------------------|--------:|---------------------------:|
| The Algorithmics       | 150     | 1,590,000                  |
| Undefined Behavior     | 210     | 2,100,000                  |
| The Traveling Salesmen | 90      | 2,250,000                  |
| Stack Overflow         | 180     | 1,845,000                  |
| The Off-by-Ones        | 60      | 1,500,000                  |

Despite having been allocated less than half the stage time of Undefined Behavior, **The Traveling Salesmen** have been allocated the greatest number of potential audience-minutes.

Their manager has withdrawn his complaint.

For now.

### Your Task

Given the list of bands, the performance schedule, and the venue capacities, determine the name of the band that has been allocated the greatest number of potential audience-minutes.

You may assume that every stage identifier appearing in the performance schedule appears in the collection of venue capacities and that exactly one band has been allocated the greatest number of potential audience-minutes.

The input consists of the two collections of records described in Part 1, followed by the collection of venue capacities. Consecutive collections are separated by a single blank line.

[Sample Input](part02-sample.txt)<br/>
[Puzzle Input](part02-puzzle.txt)

<details>
  <summary>Reveal Puzzle Answer</summary>
  <p>Segmentation Funk</p>
</details>

---

## Part 3 — You Can't Be Everywhere

A rather distressed bass player has arrived at the administrative offices of Woodstack (A-WOOOOOO!).

"I have a problem."

It turns out that several musicians appearing at the festival are members of more than one band.

This would ordinarily be of little concern. Unfortunately, the booking agency was unaware of this arrangement when it submitted its list of bands to the production company. The production company, in turn, was unaware of this arrangement when it developed the performance schedule. The bass player, however, is acutely aware of the arrangement.

The musicians' union has provided you with two additional collections of records. The first consists of a unique musician identifier
followed by the name of the musician:

~~~
M101 Ada Lovelace
M102 Alan Turing
M103 Grace Hopper
M104 Edsger Dijkstra
M105 Donald Knuth
M106 Barbara Liskov
M107 Claude Shannon
M108 Margaret Hamilton
~~~

The second identifies the bands to which each musician belongs. Each record consists of a musician identifier followed by a band identifier.

```text
M101 A104
M101 A217
M102 A104
M102 A308
M103 A217
M103 A308
M104 A308
M104 A412
M105 A412
M105 A526
M106 A104
M106 A526
M107 A217
M107 A412
M108 A526
```

You may assume that every musician is expected to participate in every performance of each band to which they belong.

A musician has a *scheduling conflict* if two performances in which they are expected to participate overlap. Two performances that occur on different days do not overlap. Furthermore, a performance that begins at the exact time another performance ends does not constitute a conflict. (The musicians are remarkably efficient at getting from one stage to another.)

Consider Ada Lovelace. She is a member of both The Algorithmics and Undefined Behavior. This is her performance schedule:

| Performance | Band               | Day | Start | End  |
|:-----------:|:-------------------|----:|------:|-----:|
| P301        | The Algorithmics   | 1   | 1400  | 1500 |
| P302        | Undefined Behavior | 1   | 1430  | 1600 |
| P305        | The Algorithmics   | 2   | 1300  | 1430 |
| P307        | Undefined Behavior | 3   | 1800  | 2000 |

On the first day of the festival, Ada is expected to perform with both bands between 1430 and 1500.

Alan Turing, on the other hand, is a member of both the Algorithmics and The Traveling Salesmen. His first performance on day one ends at 1500, precisely when his second performance begins. 

Alan has no scheduling conflict.

Examining the schedules of all eight musicians reveals the following conflicts:

| Musician         | Day | Performances | Overlap (minutes) |
|:-----------------|----:|:------------:|------------------:|
| Ada Lovelace     | 1   | P301, P302   | 30                |
| Grace Hopper     | 1   | P302, P303   | 60                |
| Edsger Dijkstra  | 1   | P303, P304   | 60                |
| Barbara Liskov   | 2   | P305, P306   | 30                |
| Claude Shannon   | 3   | P307, P308   | 60                |

A total of **five** musicians have at least one scheduling conflict.

### Your Task

Given the performance schedule, the list of musicians, and their band memberships, determine the number of
distinct musicians who have at least one scheduling conflict during the festival. A musician with multiple scheduling conflicts should be counted only once.

You may assume that every musician and band identifier appearing in the membership records is valid and that no membership record appears more than once.

The input consists of the three collections of records described in Part 2, followed by the collection of musicians and the collection of band memberships. Consecutive collections are separated by a single blank line.

[Sample Input](part03-sample.txt)<br/>
[Puzzle Input](part03-puzzle.txt)

<details>
  <summary>Reveal Puzzle Answer</summary>
  <p>110</p>
</details>

---

## Part 4 — Follow the Crowd

Woodstack (A-WOOOOOO!) is officially underway!

The festival organizers have asked you to refrain from doing that.

The scheduling conflicts have been resolved through a combination of substitute musicians, last-minute rehearsals, and some rather generous financial incentives. Fortunately, no changes to the performance schedule were necessary.

The organizers would like to know the greatest number of people occupying the performance venues at any one time during the festival.

The security contractor has installed electronic turnstiles at the entrances and exits of each venue. Each attendance record consists of a stage identifier, the day of the festival, a time in HHMM format, the number of people entering the venue, and the number of people leaving it.

Consider the following attendance records from the first two days of the festival.

~~~
S01 1 1415 3000 0
S01 1 1430 5000 0
S01 1 1500 2500 500
S01 1 1530 1000 4000
S01 1 1600 0 7000
S01 2 1300 8000 0
S01 2 1330 2000 0
S01 2 1415 1500 500
S01 2 1430 0 11000
S02 1 1345 4000 0
S02 1 1400 2000 0
S02 1 1445 500 1500
S02 1 1500 0 5000
S03 1 1430 6000 0
S03 1 1500 8000 0
S03 1 1530 3000 2000
S03 1 1600 1000 6000
S03 1 1630 0 10000
S03 2 1345 6000 0
S03 2 1400 9000 0
S03 2 1430 5000 0
S03 2 1500 0 20000
~~~

Each venue maintains its own attendance log. The security contractor has simply appended the logs to one another.

You may assume the following.

- Each venue is empty at the beginning and end of each day.
- All records for a given venue appear consecutively, ordered by day and then by time.
- There is at most one record for each combination of venue, day, and time.
- All arrivals and departures at the same minute on the same day occur simultaneously across all venues.
- In the absence of a record, a venue's occupancy remains unchanged.
- Occupancy never falls below zero or exceeds the venue's capacity.
- A person cannot occupy more than one venue at a time.

On the first day, the largest crowds at stages S01, S02, and S03 numbered 10,000, 6,000, and 15,000, respectively.

The organizers are delighted to learn that 31,000 people occupied the venues simultaneously.

Unfortunately, that's not what you've told them.

Let's see how many people were actually in the venues after all arrivals and departures at each recorded time.

### Day 1

| Time | S01    | S02   | S03    | Total  |
|:----:|-------:|------:|-------:|-------:|
| 1345 | 0      | 4,000 | 0      | 4,000  |
| 1400 | 0      | 6,000 | 0      | 6,000  |
| 1415 | 3,000  | 6,000 | 0      | 9,000  |
| 1430 | 8,000  | 6,000 | 6,000  | 20,000 |
| 1445 | 8,000  | 5,000 | 6,000  | 19,000 |
| 1500 | 10,000 | 0     | 14,000 | 24,000 |
| 1530 | 7,000  | 0     | 15,000 | 22,000 |
| 1600 | 0      | 0     | 10,000 | 10,000 |
| 1630 | 0      | 0     | 0      | 0      |

### Day 2

| Time | S01    | S02 | S03    | Total  |
|:----:|-------:|----:|-------:|-------:|
| 1300 | 8,000  | 0   | 0      | 8,000  |
| 1330 | 10,000 | 0   | 0      | 10,000 |
| 1345 | 10,000 | 0   | 6,000  | 16,000 |
| 1400 | 10,000 | 0   | 15,000 | 25,000 |
| 1415 | 11,000 | 0   | 15,000 | 26,000 |
| 1430 | 0      | 0   | 20,000 | 20,000 |
| 1500 | 0      | 0   | 0      | 0      |

At 1415 on the second day, only S01 reports a change. The 15,000 people who were at S03 at 1400 are still there. Together with the 11,000 at S01, they bring the total to **26,000**, exceeding the first day's peak of 24,000.

### Your Task

Determine the greatest number of people occupying the performance venues simultaneously at any point during the three days of the festival. Include everyone occupying a venue, regardless of whether a performance is underway.

The input consists of the five collections of records described in Part 3, followed by a single collection of attendance records. Consecutive collections are separated by a single blank line.

[Sample Input](part04-sample.txt)<br/>
[Puzzle Input](part04-puzzle.txt)

<details>
  <summary>Reveal Puzzle Answer</summary>
  <p>99029</p>
</details>

---

## Part 5 — The Headliner<br/><span style="color:#AA0000">[IN DEVELOPMENT]</span>

The last amplifier has been unplugged, the last tent has been taken down, and the manager of The Traveling Salesmen is back.

"I'd like a copy of that report you put together before the festival. We're going to use it in our press release."

You hand him the report from Part 2. He reads it carefully.

"Can we get rid of the word *potential*?"

Apparently, you have one more assignment at Woodstack (A- *>sorry<*).

Recall that one person attending a performance for one minute contributes one *audience-minute*. In Part 2, we assumed that every venue would be filled to capacity for the duration of every performance.

We now have the turnstile records. How many audience-minutes did each band actually accumulate?

### Counting the Crowd

Consider the performance by The Traveling Salesmen at stage S03 on the first day of the festival. They took the stage at 1500 and finished at 1630.

At 1430, 6,000 people were already in the venue. They had a good half hour to find a spot, but the band earns no credit for the wait.

At 1500, another 8,000 people arrived. That gave The Traveling Salesmen an audience of 14,000 for the first 30 minutes of their set.

| Time Interval | Occupancy | Minutes | Audience-Minutes |
|:--------------|----------:|--------:|-----------------:|
| 1500–1530     | 14,000    | 30      | 420,000          |
| 1530–1600     | 15,000    | 30      | 450,000          |
| 1600–1630     | 10,000    | 30      | 300,000          |
| **Total**     |           | **90**  | **1,170,000**    |

The Traveling Salesmen had the largest audience-minute total for a single performance. Their manager is delighted.

You remind him that some bands played more than once.

### The Final Tally

Here are the results for all eight performances in the sample.

| Band                   | Day 1     | Day 2     | Day 3 | Total Audience-Minutes |
|:-----------------------|----------:|----------:|------:|-----------------------:|
| The Algorithmics       | 345,000   | 855,000   | 0     | **1,200,000**          |
| Undefined Behavior     | 750,000   | 0         | 0     | 750,000                |
| The Traveling Salesmen | 1,170,000 | 0         | 0     | 1,170,000              |
| Stack Overflow         | 0         | 0         | 0     | 0                      |
| The Off-by-Ones        | 0         | 1,050,000 | 0     | 1,050,000              |

The sample contains no turnstile records for day 3. Since every venue begins the day empty, both performances that day earn zero audience-minutes.

**The Algorithmics** accumulated 1,200,000 audience-minutes, edging out The Traveling Salesmen by 30,000.

The manager studies the figures for a moment.

"How do you feel about the phrase *in a single performance*?"

### Your Task

Determine the **name of the band** that accumulated the greatest number of actual audience-minutes across all of its performances
during the three days of the festival.

- Count everyone in the venue during a performance, including anyone who arrived before the performance began.
- Apply all arrivals and departures recorded at a given time before counting the audience for the minute beginning at that time. If there is no record for that venue and minute, its occupancy remains unchanged.
- Include the minute beginning at the scheduled start time and exclude the minute beginning at the scheduled end time.
- Time spent in a venue between performances contributes to neither band's total.

You may assume that exactly one band has the greatest total.

Use the same input files as in Part 4.

[Sample Input](part05-sample.txt)<br/>
[Puzzle Input](part05-puzzle.txt)

<details>
  <summary>Reveal Puzzle Answer</summary>
  <p><em>TBD</em></p>
</details>

# 847. Shortest Path Visiting All Nodes

Difficulty: Hard
Topics  : BFS on (node, mask) from every node at once, 864's antichain bar on a graph where every node is its own key, the count bar that dies on a path of four, and an order experiment that turns out to be one experiment twice

## Problem

An undirected connected graph on `n` nodes, `n <= 12`. Return the length of
the shortest walk that visits every node, starting anywhere and revisiting
nodes and edges as it likes.

## Approach

The state is `(node, mask of nodes visited)`, with every `(u, {u})` in the
queue at level 0. As in 864 the mask is a partial order: `{0, 1}` and `{0, 2}`
at node 0 are incomparable. So the bar at a node is the set of masks already
queued there with none a subset of another, a push is dropped when a queued
mask contains it, and a surviving push evicts the subsets it dominates. Every
edge costs 1, so the bar goes on at the push. Every mask queued at `u` holds
`u`, so the set is at most `C(n - 1, (n - 1) // 2)` wide, 462 at `n = 12`.

What is different from 864 is that there are no locks. Every node is a key,
the mask grows at every first visit, and nothing is ever walled off.

## Exhaustive, against a layer oracle

Every connected graph on `n` labelled nodes, every edge subset that is
connected. The oracle keeps each layer as a set of states with nothing marked
and agrees with the layered search on every graph to `n = 5` and every seventh
at `n = 6`.

| n | graphs | antichain bar | count bar | count mark | one mark | pops saved | widest | bound |
|---|---|---|---|---|---|---|---|---|
| 3 | 4 | 0 | 0 | 0 | 4 | 0.0% | 2 | 2 |
| 4 | 38 | 0 | 6 (15.8%) | 6 | 38 | 0.0% | 3 | 3 |
| 5 | 728 | 0 | 215 (29.5%) | 215 | 728 | 0.2% | 6 | 6 |
| 6 | 26704 | 0 | 11246 (42.1%) | 11246 | 26704 | 3.4% | 10 | 10 |

Random connected graphs on 8 nodes, a random tree plus random edges, 2000 at
each edge count. The bound is `C(7, 3) = 35`.

| edges | count bar | count mark | antichain bar | pops saved | widest |
|---|---|---|---|---|---|
| 7 | 83.3% | 83.3% | 0 | 0.0% | 35 |
| 9 | 76.6% | 76.6% | 0 | 9.6% | 28 |
| 12 | 67.1% | 67.1% | 0 | 14.1% | 26 |
| 16 | 41.0% | 41.0% | 0 | 13.3% | 31 |
| 22 | 11.9% | 11.9% | 0 | 5.1% | 35 |
| 28 | 0.0% | 0.0% | 0 | 0.0% | 35 |

## What the columns say

- **The count bar**, one number per node, the most nodes any queued arrival
  had visited, dies on the path `3 - 0 - 1 - 2`. The answer is 3. The arrival
  at 1 holding `{0, 1, 2}` sets the bar at 1 to 3, and the arrival at 0
  holding `{0, 1, 3}`, which needs to go through 1 to reach 2, is then dropped
  at 1 for holding no more. It says -1. On the 728 graphs at `n = 5` it is
  wrong on 215, says -1 on 49 of them and too long on the rest, 7 where the
  answer is 4. The sparser the graph the worse: 83% on trees of 8 nodes and
  0% at 28 edges.
- **The count mark**, one visited mark per `(node, number visited)`, `n^2`
  states for `n 2^n`, is wrong on exactly the same graphs as the count bar.
  Every exhaustive row, every random row, and every order below. It keeps
  strictly more states and it never helps. I do not have the argument.
- **One mark per node is dead before the first pop**, because every node is
  a start and so every node is marked. Wrong on every graph with `n >= 3`,
  for a reason that has nothing to do with order, so 864's open question
  about the move order cannot be asked of it here.
- **It can be asked of the count bar, and the answer comes in two halves.**
  At `n = 5`, all 120 adjacency orders are wrong on exactly 215 graphs and
  all 120 start orders are wrong on exactly 215, and the 215 is a different
  set under every one of the 240. At `n = 6` the count moves with the order,
  11037 to 11246 over six sampled orders. And for each permutation the
  adjacency column and the start column have the same count on different
  sets, which is a relabelling: sorting the adjacency lists of `G` by `pi` is
  the default search on `pi(G)` with the starts in the order `pi` lists them,
  and the set of labelled connected graphs is closed under relabelling. So
  that was one experiment run twice.
- **The pin is per isomorphism class, not a total that balances.** The
  order does change the answer on single graphs at `n = 5`, 204 of the 728
  under the 120 adjacency orders, so no graph is order-free in general. But
  all 21 classes hold their own wrong count under every one of the 120, 13
  of them nonzero, and the 215 is those 13 added up. At `n = 6`, 78 classes
  are wrong and pinned and 20 move, and over 60 orders the total runs 10984
  to 11246. The ascending order is the worst of the 60, and the worst on 14
  of the 20 moving classes. My guess was that a class moves when the first
  start's own place in the other lists matters. That holds on 16 of the 20,
  misses 4, and fires on 3 that do not move (and on `K_{2,3}` at `n = 5`,
  which is pinned). What pins a class I still do not have.
- **An interaction is needed to move, and is not enough.** Summing a class
  over its labellings averages one member over adjacency orders `a` and
  start orders `b` together, so if the member's wrongness is `g(a) + h(b)`
  each part averages to a constant and the class is pinned. Over 40 x 40
  pairs on one member of each `n = 6` class: 15 classes never change, 12
  depend on the start order alone, none on the adjacency order alone, and
  85 have `a` and `b` interact. All 20 moving classes are among the 85, so
  the argument holds as far as it goes. But 65 interacting classes are
  pinned anyway, and the guess that interaction is what moves a class is
  wrong for three in four of them. Something in the class's own symmetry
  still cancels.
- **It is not the class's symmetry.** Counting automorphisms on the same
  112 members: the 20 moving classes have median `|Aut| = 2` and the 65
  pinned interacting ones median 4, but 5 of the 65 have no symmetry at
  all, so their total is 720 distinct labellings with nothing to pair up,
  and they are pinned anyway. The interaction is as large on both sides,
  0.44 of the grid's variance on the movers and 0.41 on the pinned. What
  differs is how often the member is wrong: 0.24 of the 40 x 40 grid on
  the movers, 0.48 on the pinned interacting classes, 0.50 on the
  start-only ones. So the cancellation is in the member's own wrongness
  across the diagonal `a = b`, not in the class. My next guess is that a
  pinned member is wrong on an exclusive-or of one comparison in `a` and
  one in `b`, which is near half the grid and averages flat; not tested.
- **It is not an exclusive-or either.** If a member were wrong on one fact
  about `a` xor one about `b`, every row of its grid would be one row or
  that row's complement. No interacting class is that exactly, 0 of the 65
  pinned and 0 of the 20 movers. The best such pattern gets 0.82 of the
  grid right on the pinned and 0.89 on the movers, against the 0.52 and
  0.76 that answering the same thing everywhere would get, so it explains
  more of the pinned classes and still leaves a sixth of the grid. What
  the run showed that I did not ask for: the 40 adjacency orders give only
  7 distinct rows on the median class, on both sides. The adjacency order
  reaches the answer through a few facts and not through the whole
  permutation. Which facts I do not know.
- **It is not the first neighbour.** The search sees the adjacency order
  only as six sorted lists, so I guessed the row is picked by which
  neighbour comes first in each list, at two or three nodes. Orders that
  agree on all six first neighbours give different rows on 59 of the 85
  interacting classes, 13 of the 20 movers and 46 of the 65 pinned, so
  the rest of a list matters on most of them. The part that held: the
  full lists at 2 nodes are enough to fix the row on the median class,
  at most 3 on a mover and 4 on a pinned one. That is a floor and not a
  count. The 40 orders give 39 or 40 different sets of lists, so a pair
  of nodes is tested only where two orders happen to agree on it, and
  all 720 orders would test it properly.
- **Two nodes is the count, and they are not always the busiest two.** Over
  all 720 orders a member has 360 distinct sets of lists on the median
  mover and 480 on the median pinned class, and still only 8 and 7
  distinct rows. The fewest nodes whose lists fix the row stays at 2 on
  the median of both, so the floor was the answer there. I had guessed 3
  on the pinned side. The tails did grow, to 4 on a mover and 5 on a
  pinned class, and only one class of the 85 needs every node that has a
  choice to make. The second half of the guess, that the deciding nodes
  are the highest-degree ones, holds on 14 of the 20 movers and 39 of the
  65 pinned, and on 8 and 28 the deciding set is the only one of its size.
  So on a third of the classes a node with fewer neighbours carries the
  row, and I do not know what marks it.
- **Where the busiest nodes do not decide, the busiest node mostly does not
  matter at all.** On 32 of the 85 interacting classes no deciding set is
  the highest-degree nodes, and on 25 of those the busiest node is in no
  deciding set of the smallest size: its list can be put in any order and
  the row needs the others only. The busiest node is a cut vertex on 21 of
  the 32 against 19 of the 53 where the busiest nodes do decide. I guessed
  the deciding nodes would be the ones on a cycle, two neighbours or more
  and not a cut vertex. Some deciding set is made of those on 30 of the 32,
  but also on 46 of the 53, so being on a cycle does not mark them.
- **A list can matter only where one pop gets two pushes past the bar, and
  that is far from enough.** The busiest node gets two or more past at one
  pop on every class, including all 25 where its list can be in any order.
  No deciding node has a fan under 2, as it must not, but 46 of 116 wide
  nodes on the movers and 141 of 337 on the pinned interacting classes are
  in no smallest deciding set. I guessed the wide nodes were the deciding
  ones; they are exactly those on 3 movers and 8 pinned classes.
- **The two pushes' lines do meet, everywhere, and that marks nothing
  either.** A list can only act where a push finds the bar last set at the
  same depth by a line that split from it at that node's pop. Every
  deciding node splits such a meeting, as it must. But the nodes that split
  one are the wide nodes again, 46 extra on the movers and 140 on the pinned
  classes, ties at equal count are 79% of the meetings on both sides, and
  the idle hub splits a tie on all 25 classes where its list does not count.
  I guessed the tie splits were the deciding nodes; they are on 3 and 8.
- **The hub's ties are mostly between different masks.** A tie keeps one of
  two arrivals with the same count, and two equal masks would be one state
  either way. They are not: 0.11 of ties are equal masks on the movers and
  0.13 on the pinned classes, and the idle hub's ties are all equal masks on
  none of the 25 classes where its list does not count. I guessed they were;
  the unequal-tie splits are the deciding nodes on the same 3 and 8.
- **Distance to full does not sort the ties either.** A refused mask could
  only cost the answer if it was nearer full than the kept one. The idle hub's
  unequal ties are all at equal distance on 3 of 25 classes (0.81 and 0.68 of
  them are), refused-nearer splits are the deciding nodes on 5 and 15, and on
  the movers 8 deciding nodes split no refused-nearer tie at all. The true
  distance is the wrong yardstick; the count bar's own remainder is next.
- **The count bar's own remainder does not sort them either.** Run fresh from
  one state, the bar's remainder equals the true distance on 0.94 and 0.88 of
  the states a tie asks about, so refused-nearer splits are the deciding nodes
  on 4 and 14, the idle hub refuses no nearer mask on 3 of 25, and the same 8
  mover deciding nodes split none. A fresh bar sees an empty graph; flipping
  the tie in the real run is the yardstick left.
- **Flipping one tie at a time gets closer and is still not it.** Rerun with
  one unequal tie turned the other way, the kept arrival dropped and the
  refused one queued, 0.11 of flips move the answer on the movers and 0.19 on
  the pinned interacting classes. The splits of the flips that move it are
  exactly the deciding nodes on 8 of 20 and 26 of 65, twice either sort, with
  27 and 86 extra nodes, and 4 and 3 deciding nodes split no moving flip. The
  idle hub's flips never move it on 11 of 25. And 0.02 of flips move the
  answer on the 15 classes whose verdict no list order and no start order
  changes, so a single flip is a run no reorder makes: a new list order turns
  many ties together.
- **Flipping every tie at one node together is no closer.** Turned as a
  group, all the unequal ties split at one node, the nodes whose group moves
  the answer are exactly the deciding nodes on 7 of 20 movers and 28 of 65
  pinned interacting classes, with 22 and 81 extra and 7 and 3 deciding
  nodes whose group never moves it. On the 15 classes nothing moves, 0.03 of
  groups move the answer. A reorder also changes which arrival wins a bar by
  count between the split and the tie, and no flip of ties copies that.
- **The antichain reaches its bound** at every `n` in the exhaustive table,
  on trees and on dense graphs at 8 nodes, and 462 of 462 at 12 nodes from
  45 edges up.
- **The bar fires in the middle of the edge range and never at the ends.** On
  a tree a mask is a subtree, the cheapest walk covering `S` and ending at `w`
  costs `2 E(S) - max_{s in S} d(s, w)`, and adding `k` nodes to `S` adds
  `2k` edges and at most `k` to that distance, so a superset always arrives
  strictly later and the bar has nothing to drop. On the complete graph
  `(w, M)` is first reached at level `|M| - 1`, same thing. Measured, 0.0%
  of the pops saved on both, and up to 47% at 20 edges on 12 nodes.

## At the statement's size

12 nodes, three random graphs at each edge count.

| edges | layered pops | time | antichain pops | time | saved | widest | count bar wrong |
|---|---|---|---|---|---|---|---|
| 11 | 975 to 2753 | 0.00 to 0.01s | the same | 0.01 to 0.02s | 0% | 23 to 77 | 3 of 3 |
| 14 | 2479 to 4176 | 0.00 to 0.01s | 1792 to 3130 | 0.01 to 0.02s | 21% to 28% | 30 to 62 | 2 of 3 |
| 20 | 8075 to 10201 | 0.01s | 5413 to 5496 | 0.06s | 33% to 47% | 85 to 86 | 2 of 3 |
| 30 | 19584 to 20436 | 0.02 to 0.03s | 14484 to 15562 | 0.6 to 0.8s | 22% to 28% | 292 to 330 | 1 of 3 |
| 45 | 23640 to 24009 | 0.03s | 22485 to 23146 | 2.2 to 2.3s | 4% to 5% | 462 | 0 of 3 |
| 66 | 24433 | 0.04 to 0.06s | 24433 | 3.4 to 3.7s | 0% | 462 | 0 of 3 |

Each push scans the node's antichain in Python, and at 462 masks a node that
is 70x slower than a bit test for a saving of 4%. 864 was 2.1x slower at its
worst. The bar is right everywhere and worth having nowhere on this problem.

## What I had wrong

Seven predictions written before the run. Three right, one half, three wrong.

- **Right:** layered and the antichain bar match the oracle on every connected
  graph to `n = 6`.
- **Wrong:** the count bar wrong on about 10% at `n = 5` and 30% at `n = 6`.
  29.5% and 42.1%.
- **Wrong:** the count mark wrong on about 15% at `n = 5`. 29.5%, and on
  exactly the count bar's graphs.
- **Wrong:** the adjacency order moves the count bar's wrong count by at least
  20% at `n = 5`, the start order by less. Neither moves it at all at
  `n = 5`, and the two are the same experiment.
- **Right:** the widest antichain reaches the bound, 6 at `n = 5` and 10 at
  `n = 6`.
- **Half:** at 12 nodes the bar saves over half the pops on a tree and under
  10% on the complete graph, and is slower everywhere. 0% on a tree, with
  an argument, 0% on the complete graph, and 2x to 70x slower.
- **Right:** the fewest-edges failure of the count bar has 4 nodes. The path
  on 4 nodes.

## Bounds

`O(2^n (n + m))` time and `O(n 2^n)` space for the layered search. The
antichain bar holds at most `C(n - 1, (n - 1) // 2)` masks per node and scans
them on each push, so its worst case is `O(2^n (n + m) C(n - 1, (n - 1) // 2))`,
and the oracle is `O((n 2^n)^2)`.

## Files

- `python/solution.py`

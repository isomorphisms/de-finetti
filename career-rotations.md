# When do the rules of the job save us from keeping the order?

[The assignment calculation](career-assignments.md) allows every string of a’s and b’s. Real schedules can rule most strings out. Here is a way to tell exactly when that restriction makes a finite extra record possible.

Suppose **a** is a field shift and **b** a shop shift. A rotation consists of one or two field shifts followed by a shop shift. After the last rotation one can stay in the field indefinitely. Allow stopping at any prefix. Let the goal be to have completed at least one rotation.

Consider three contracts. Under each one the worker has logged seven field shifts and two shop shifts. Under each one the worker can now do only field work. The goal holds now and after every permitted continuation.

| Contract | Number of field shifts before the last shop shift | Final run k | Stipulated chance of leading |
| --- | --- | --- | --- |
| One field shift per rotation | 2 | 5 | 63/128 |
| Choose one or two at entry and keep that schedule | 2 or 4 | 5 or 3 | 63/128 or 15/32 |
| Choose afresh on every rotation | 2, 3 or 4 | 5, 4 or 3 | 63/128, 31/64 or 15/32 |

The middle value in the last row is witnessed by **ab aab aaaa**. The four trailing field shifts make the next shop shift inadmissible. Even the smallest trailing count in the table is three, beyond the maximum of two inside a rotation.

Write m for total field shifts and n for total shop shifts. When n ≥ 1 and m = 2n + 3, every history under any of the three contracts with these totals has the very same future. Since the leading probability strictly increases with k, the three contracts require **one, two and n + 1 distinct answers** respectively. In the last contract each number of long rotations from zero through n is attainable. Under the second contract one bit identifying the agreed schedule suffices for every history with a shop shift. Before the first shop shift the counts already settle the word. The [offline calculation](career-calculator.html) checks all 510 choices of rotation lengths for n = 1 through 8 at these totals.

Thus a finite list of rules can leave an unbounded amount of order information missing. The fractions here come solely from the [stipulated matrices](https://github.com/isomorphisms/de-finetti/issues/5). Assigning the two names to the letters says nothing about actual field or shop work.

## Counting the answers exactly

Use the [continuation state](career-continuations.md) q = (D,L), recording every allowed and every successful suffix. Given a feasible triple (m,n,q), take the set

> Runs(m,n,q) = { k | an admitted history with these counts and this state ends in exactly k consecutive a’s }.

When there is no b, k = m. Otherwise each k gives exactly one endpoint matrix and distinct k’s give distinct matrices. Therefore **the minimum number of extra labels at that record is the size of Runs(m,n,q)**. Distinct matrices force different labels. Conversely use the position of k in the increasing list. If updates may consult the counts and q, they can decode k, add one on a or reset it to zero on b, update the other fields and encode again. This bounds the number of persistent labels, with no bound on the work to compute the lists.

There is a direct test with counts alone. Fix n > 0. For each i, stop just on the nth b with i field shifts accumulated. From all such prefixes together, the possible final field counts with no further b form an integer interval starting at i, if any prefix exists. It can be unbounded. Prefix closure gives every intermediate stop. At a given m each covering interval contributes exactly one run length m − i. Thus the counts suffice precisely when these intervals for different i never overlap at the same n. To condition further on q, retain only the points attainable in q. Holes can then appear.

## A finite graph test

Assume the admitted continuation states form a **finite deterministic graph** with an initial vertex. Omit forbidden edges. A letter traces at most one edge from each vertex. Use only reachable vertices. We ask for a finite deterministic device that reads the letters in order, without seeing the counts while it reads. At the end a decoder gets the device state, m, n and q. Can it return the exact matrix?

Mark each vertex x from which **b followed by any finite number of a’s** is allowed. Require a b edge first. Starting at its target, follow only a edges and mark x exactly if a vertex repeats on that a walk. Group mutually reachable vertices into strongly connected components. A route records the particular edges crossing between components on the way from the start to a marked x. It includes the choice of x. There are finitely many routes, since leaving a component and then returning would make it part of the same component.

**Criterion.** The following conditions are equivalent.

1. The sizes of Runs(m,n,q) have a common finite bound.
2. On each route to a marked vertex, every directed cycle in the visited components contains b, and all those cycles have the same ratio of a’s to b’s. Different routes may have different ratios. Routes without cycles pass.
3. A finite deterministic device of the stated kind suffices.

It is enough to check simple cycles, since a closed walk splits into simple cycles. The test concerns cycles that can contribute to the past *before* the last b. A long string of a’s possible only after all shop work has ended creates no difficulty by itself.

### Why an offending route defeats every finite record

Fix a marked x. Consider prefixes reaching x with the same number j of b’s but different numbers i of a’s. Choose any finite collection of them and let M be the largest i. Append b followed by M − i copies of a to each. All resulting counts are (M,j + 1), with distinct final runs. If each set of runs has size at most B and the graph has s vertices, at most sB different i’s are possible at any j, even allowing the end states to differ.

An a-only cycle on the route breaks that bound by repeating it. For two cycles with different ratios, let their counts be (p,r) and (t,u), with r,u positive. Within each visited component we may detour to the required cycle bases and continue to the prescribed exit. Fix those connecting walks once. For h = 0,…,N insert u·h copies of the first cycle and r·(N − h) copies of the second.

> Extra b’s = ruN.

> Extra a’s = rtN + (pu − rt)h.

The second number takes N + 1 different values. Choose N larger than sB. This proves 1 implies 2.

### Why the test suffices

On a passing route with common ratio λ, give an a weight 1 and a b weight −λ. Every closed walk inside a visited component has weight zero. Any two walks between the same entry and exit within that component have equal weight, since one can append the same return walk to both. The crossing edges are fixed. Thus for **every** prefix on this route reaching x,

> i − λj = c

for a constant c computed from any one such prefix. For an acyclic route take λ = 0. The constants are rational and the reconstructed counts are integers.

A finite device keeps its current vertex and list of crossing edges. Immediately before traversing each b it saves the current route and vertex, overwriting the previous copy. It also counts trailing a’s up to s, saturating there. At readout there are three cases.

- With no b return k = m.
- If the saved vertex is unmarked, fewer than s trailing a’s are possible. Otherwise a vertex would have repeated after b. Read the counter.
- If it is marked, the saved route gives i = λ(n − 1) + c. Return k = m − i.

This proves 2 implies 3. A device with R states can give at most R answers at any one (m,n,q), proving 3 implies 1.

In the fixed-schedule example the cycles with ratios 1 and 2 are on alternative routes. Allowing a fresh choice makes both available on the same route. That is the precise change responsible for the unbounded ambiguity.

## One bit to report can take many states to compute

The size of the final label set need not be the size of a device that reads letters alone. For any positive N put d = N! and admit the prefixes of the words

> a<sup>d</sup> b a<sup>k</sup> and a<sup>2d</sup> b a<sup>k</sup>, for k ≥ 0.

Again mark success after the first b. Given the counts there are at most two possibilities. At (3d,1) the two final runs are 2d and d. Both histories have exactly the same successful and admissible suffixes, all strings of a’s. One extra bit is necessary and sufficient there.

In any deterministic device with at most N states, iterating a from any state enters a cycle in fewer than N steps. Its period divides d. Hence a<sup>d</sup> and a<sup>2d</sup> act identically on every device state. Swapping those two blocks around b leaves the device state unchanged. The decoder also sees identical counts and continuation states, yet must give different matrices. This lower bound assumes the device sees only letters until readout.

## Computing the sharp bound

If the graph test passes, the construction gives a finite upper bound. One can find the smallest uniform number of final labels without guessing a cutoff on career length.

For each q, use a finite automaton accepting paths to q. Mark the final run by changing its a’s to a new letter z. The automaton can guess the last b, require only z’s thereafter and simulate a for each z. Include the no-b case as an all-z word. Counting a, b and z gives (i,n,k), hence (m,n,k) by m = i + k.

The [Parikh image of a regular language](https://arxiv.org/abs/1002.1464) is effectively a finite union of sets consisting of one base vector plus arbitrary nonnegative integer multiples of finitely many period vectors. Membership therefore has a formula using just integer addition, order and quantifiers. For fixed r, ask whether some q and common m,n admit r strictly increasing k’s in that formula. This is a finite disjunction of [decidable Presburger questions](https://archive.model.in.tum.de/um/courses/auto/ws1516/zsmaterial/presburger.pdf). The largest feasible r is the sharp bound. In particular, ruling out r = 2 tells us exactly when the existing record suffices.

All these tests concern what information the stipulated observation discards. They assume the set of permitted histories is specified. A missing route in a sample of personnel files does not specify that set.

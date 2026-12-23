# What would it take never to know?

[Back to the candidate toposes](README.md)

Two threaded rods lie under separate covers. Do they have the same handedness? Write P for “they match.” Record a left-handed thread as L and a right-handed thread as R, listing the rods from left to right. P holds in LL and RR.

Suppose I may lift **one** cover. If I lift the left one and see L, I have learned something. I can discard RL and RR. I still have LL and LR, which disagree about P.

| What I may inspect | Rows after inspection | Can I settle P? |
| --- | --- | --- |
| Left rod | {LL, LR}, {RL, RR} | Neither outcome settles it. |
| Right rod | {LL, RL}, {LR, RR} | Neither outcome settles it. |
| Both, retaining the first answer | {LL}, {LR}, {RL}, {RR} | Every outcome settles it. |

If choosing one cover rules out ever inspecting the other, every permitted history leaves P unsettled. I can even inspect the chosen rod repeatedly. Allow me to follow one inspection with the other and the first two rows of the table give me the third by intersection. For instance, {LL, LR} ∩ {LL, RL} = {LL}.

The difference lies in **which observations can be made together**. Nothing about threads tells us whether anyone experiences the match as a live possibility. We can stipulate C(P) throughout the four cases, or nowhere, without changing a single inspection.

## Which outcomes count?

A history records the observations already made. Its **row** U consists of all cases consistent with that record. Assume U is nonempty, the underlying P is fixed, and observations only discard cases. An extension has a row V ⊆ U. Include the present history among its own extensions.

At a history, K(P) means U ⊆ P and K(¬P) means U ∩ P = ∅. Use classical negation here. Write □ for “at every admissible extension, whatever the outcome.” Let C₀(P) record the experience at the outset.

| Claim | Formula |
| --- | --- |
| I cannot exclude P | ¬K(¬P) |
| Neither answer is certain now | ¬K(P) ∧ ¬K(¬P) |
| I will never be certain that P holds | □¬K(P) |
| I will never be certain either way | □(¬K(P) ∧ ¬K(¬P)) |
| I am certain of the present affirmation, and P will remain unsettled | K(C₀(P)) ∧ □(¬K(P) ∧ ¬K(¬P)) |

Even at e in the [five-case model](README.md), where I can already exclude P, I have □¬K(P). **Two-sided permanence holds exactly when every reachable row is mixed.** Indeed, failure of K(P) supplies a case outside P, and failure of K(¬P) supplies one inside. Conversely, those two cases prevent either certainty.

One deciding outcome suffices to defeat the box. Suppose I must start on the left and may inspect the right rod **only if the left thread is L**. Then {RL, RR} stays mixed forever, while {LL, LR} can split. If the actual case is RR I can never decide. Before inspecting anything I cannot assert this for every case I still admit. To ask only about a fixed case, restrict the box to extensions whose rows contain that case.

### What stays certain about the affirmation?

If U ⊆ C₀(P), every later row V ⊆ U still certifies that earlier report. Even learning that the rods differ is consistent with remembering that a match once seemed possible. Continuing to experience it at every later stage would be a further claim.

Keep {a, b} and {c, d} intact in the five-case model. Both have permanent uncertainty. Only the first has K(C₀(P)). At {c, d} I can even certify the absence of the experience, K(¬C₀(P)). Merely failing to certify its presence, ¬K(C₀(P)), would be weaker.

### How much structure does Set/W need?

The original K acts on subsets of W from outside the topos. In Set/W an internal function Ω → Ω on truth values acts separately at each case. At a it sees the same input for {a} and {a, b}, yet K must reject the first and accept the second there. It needs access to the other cases.

We can supply that access explicitly. In the fibre at each case w, put a copy of W, the subset P of that copy, and the family of rows reachable from w's present row, including every outcome. With membership in a row as a relation, the following is an internal statement about those data.

> For every reachable row V there exist cases inside V, one satisfying P and one failing P.

Here we supply the family as a parameter. In the next construction the arrows themselves specify which rows we must consider.

## Presheaves on histories

Keep the two inspections as alternative futures. In the category of histories draw one arrow from each history to each of its prefixes, including itself. A presheaf on this category restricts data from an earlier history to a later one. Histories with the same remaining cases may still have different inspections available.

At a history with row U, let H give the set of **all subsets of U**. Restrict a subset to a later row V by intersecting it with V. Intersecting successively with nested rows gives the same answer as restricting directly. The assignments p(U) = P ∩ U and experience(U) = C₀(P) ∩ U therefore give compatible sections. The full and empty subsets give sections ⊤ and ⊥ of H.

We can now write three ordinary equality propositions in the internal language.

| Proposition | Equality in H | When it holds at U |
| --- | --- | --- |
| Yes | p = ⊤ | Every case satisfies P. |
| No | p = ⊥ | Every case fails P. |
| Affirmed | experience = ⊤ | Every case carries the initial affirmation. |

**Affirmed ∧ ¬(Yes ∨ No)** expresses the last line of the modal table internally. To see why, write “forces” for “holds at this stage.” A history forces a disjunction when it forces one of the disjuncts. It forces a negation when no extension, itself included, forces the negated formula. Applying these rules gives exactly the mixed-row test above.

For instance, after seeing L on the left, neither Yes nor No holds. If I may still lift the other cover, I cannot assert ¬(Yes ∨ No) either. If that observation is barred and only repetitions are allowed, I can assert it. The row {LL, LR} is identical both times.

**Why not use ¬Yes for No?** With the second cover barred I have ¬Yes, since no extension can establish a match. I lack No, since LL remains. The hidden subset p is an element of H. The equalities about it are propositions. For a single internal proposition Q, the proposed analogue ¬(Q ∨ ¬Q) is contradictory even intuitionistically. Assuming it gives ¬Q, which supplies the very disjunction denied.

This also bears on [“no idea”](README.md). Take two successive stages with the same mixed row. The initial report stays fixed. Add a separate proposition, “an affirmation has occurred by now,” which holds only at the second stage. This is consistent with restriction since it stays true once established. At the first stage neither it nor its negation is forced. We can still record “I had no idea at the outset.” The new affirmation settles nothing about P.

[Thomas Streicher, *Introduction to Category Theory and Categorical Logic*, Theorem 13.8](https://www.its.caltech.edu/~matilde/CategoricalLogic.pdf#page=102) gives the presheaf forcing rules.

## Sheaves on observable cases

Suppose instead that observable regions of the case space W form a topology. An observation can restrict an open U to any nonempty open V ⊆ U. Use the same H on opens. It is a sheaf because subsets agreeing on overlaps glue uniquely by taking their union.

The largest open on which Yes holds is the interior of P. Similarly No holds on int(W ∖ P) and Affirmed on int(C₀(P)). Internal negation takes the interior of the complement. Thus the open where uncertainty is permanent is

> int(W ∖ (int(P) ∪ int(W ∖ P))) = **int(∂P)**.

A point on the boundary of P has both kinds of case in every neighborhood. A point in the **interior** of that boundary has a neighborhood in which *every nonempty open subregion* still contains both kinds. This is the difference between permanence at a case and being able to assert it throughout some observable region.

Take W = {a, b, c, d, e}, P = {a, c} and C₀(P) = {a, b}. Start with all unions of the original rows. In each subsequent line add the indicated observations, retaining the earlier ones.

| Observable regions | Yes | No | Boundary of P | Permanent uncertainty |
| --- | --- | --- | --- | --- |
| Unions of whole rows | ∅ | {e} | {a, b, c, d} | {a, b, c, d} |
| Also open {a} | {a} | {e} | {b, c, d} | {c, d} |
| Also open {b} | {a} | {b, e} | {c, d} | {c, d} |

In the middle line an observation can single out a. Silence alone cannot single out b. Every neighborhood of b contains a, so b stays on the boundary. Yet every such neighborhood admits the decisive subregion {a}. In all three lines Affirmed holds on {a, b}.

**Local answers.** In the last line the cover {a}, {b} makes Yes ∨ No hold on {a, b} in the sheaf model. The answer varies between the two pieces. Neither answer holds uniformly there. In the presheaf of histories with the same two outcomes, the parent forces neither the disjunction nor its negation. Both models agree that permanence fails there.

**A limit of using opens of W.** Make both single-rod inspections observable as opens and their intersections are automatically open too. This gives the wrong answer when only one cover may ever be lifted.

We can still use sheaves if we change the space. Take histories as points and let the opens be sets closed under extension. “I chose the left cover” and “I chose the right cover” are now disjoint opens under the one-cover rule. Yes and No are open because a conclusive answer survives refinement. The smallest neighborhood of a history consists of all its extensions, so ¬(Yes ∨ No) again tests exactly those extensions.

[Ingo Blechschmidt, *Using the internal language of toposes in algebraic geometry*, Definition 2.1 and Table 1](https://ncatlab.org/nlab/files/Blechschmidt-InternalLanguage.pdf#page=18) gives the sheaf forcing rules.

## Does one alternative have to survive forever?

At LL, seeing the left thread leaves LR as a counterexample to a match. Seeing the right thread leaves RL instead. Under the one-cover rule **each observation leaves some counterexample**, though **no single counterexample survives both choices**.

There is a useful case in which we can interchange those quantifiers. Fix an actual case in a finite row. Suppose any two attainable rows containing it admit a further attainable row containing it inside their intersection. There are only finitely many distinct rows. Repeatedly taking common refinements gives one attainable row inside them all. If uncertainty is permanent, an opposite case in that row survives every observation.

Finiteness matters. Take all infinite sequences of L and R as possible inspection records. Let P say that R occurs infinitely often. Every finite prefix has a continuation entirely of L and another entirely of R. Even though any two prefixes of the actual record have a common refinement, every distinct record eventually differs from it. No fixed alternative survives. Admitting the complete record as an observation would decide P.

The formula for permanence can live inside the model. Which histories count, whether results can be retained together and whether a completed infinite record counts are assumptions about what the observer can learn. None of them determines whether the observer feels that P could be so.

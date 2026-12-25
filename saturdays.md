# What does the professor see?

[Back to the candidate toposes](README.md)

Every Monday a professor reads a factory worker’s proofs. The professor knows the student by name, knows where she works and has never seen her on the factory floor.

By noon on Saturday her feet hurt. She’s got six hours left on the concrete. She took the shift to make a payment on the money she borrowed for school.

The professor can put a finger on the line where her proof needs a single bound that works at every point. They’ve been over three drafts together. In advising her to borrow for another year, the professor allows that this would be “a considerable financial burden.”

How can someone so exacting about the proof be so casual about the cost? In this example the professor looks at her proofs every week. Because the professor never looks at what she does to pay for the instruction, no particular afternoon at the factory comes to mind.

“How’s she paying for school?”

“She works Saturdays.”

Ask again four weeks later. Same answer. She’s worked four more Saturdays.

## Where did the extra Saturday go?

At eighteen she could subtract $60,000 from $80,000. She could imagine having to work Saturdays either way. What could she picture herself doing for the extra $20,000?

Suppose we can now point to **one** difference the borrowing made. Pick two consecutive Saturdays. Holding the rest of her budget fixed, she’d work the first either way. Only the larger payment obliges her to work the second. We’ve had to supply this much of her life to make the comparison. Neither balance tells us which shifts she’d need.

| Borrowing | Shifts needed in those two weeks | What she pictured at eighteen |
| --- | --- | --- |
| $60,000 | First Saturday | Work on Saturday |
| $80,000 | First and second Saturdays | Work on Saturday |

Take the difference first and describe it. We get “work on Saturday.” Describe each arrangement first and take the difference between the two sets of descriptions. We get the empty set. There’s no new *kind* of work. She still has to go in again.

Now let W consist of *all* the shifts needed under the larger loan over the period we want to compare. Assume the shifts needed under the smaller loan form a subset A of W. Call the extra shifts E = W ∖ A. Give each shift a description and write q for the map that forgets everything else. For a set of shifts S, q(S) collects their descriptions, keeping each once however often the work recurs.

- q(E) gives the descriptions of extra shifts.
- q(W) ∖ q(A) gives the descriptions that appear for the first time under the larger loan.

The second set is contained in the first. **They differ exactly at descriptions shared by an extra shift and a shift she’d work anyway.** Every description in q(W) comes from a shift in A or in E. Removing q(A) therefore leaves exactly the descriptions of extra shifts that never occur in A.

This is the row calculation from the [five-case model](README.md). Group the shifts by description. A row contributes to the first set if *some* shift in it is extra and to the second if *every* shift in it is extra. Pulling the two sets back to W gives ¬K(¬E) and K(E) respectively. Here K(E) asks whether the description alone guarantees that the shift is extra. The gap consists of the mixed rows.

To make the two operations agree, split each mixed row into the shifts she’d work anyway and the extra ones. This is the coarsest refinement that works. Any successful refinement has to separate every such pair. The refinement can still leave the first extra Saturday indistinguishable from the tenth. Even an exact count leaves open what it feels like to stand through the tenth.

## Did Saturday enter the advice?

Suppose the student has now told the professor about the second Saturday in detail. Compare two conversations in which the professor grants the same extension and recommends the same extra year.

| What the professor considers | First conversation | Second conversation |
| --- | --- | --- |
| Moving Monday’s deadline | The second Saturday | The second Saturday |
| Whether another year is worth the cost | Her first unaided proof | Her first unaided proof and the second Saturday |

Both conversations have the same questions and the same set of particulars. Ask afterward what the student did that Saturday and you can get the same detailed answer. A relation between questions and particulars records **which particular came to mind in connection with which question**. The two relations in the table have identical projections.

In the first conversation the professor thinks of Saturday in granting an extension and gives it no thought in reckoning what school costs. Even “I have no idea whether the proof was worth that Saturday” would bring the two together. We have no grounds here for saying the professor assigned the pain zero weight or judged that some benefit cancelled it out.

The calculation starts once we supply shifts and descriptions. If the student can’t picture a working week at all, we lack the inputs to that calculation. She might still say, “Repayment could mean hard work.” With P standing for “Repayment will mean hard work,” the [first model](README.md) lets us record C(P) without supplying a single shift.

At eighteen she’s being asked to imagine a working life she’s yet to live. The work missing from the professor’s reckoning is going on now, out of sight.

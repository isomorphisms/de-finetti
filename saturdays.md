# What does the professor see?

[Back to the candidate toposes](README.md)

Every Monday a professor reads a factory worker’s proofs. The professor knows the student by name, knows where she works and has never seen her on the factory floor.

By noon on Saturday her feet hurt. She’s got six hours left on the concrete. She took the shift to make a payment on the money she borrowed for school.

The professor can put a finger on the line where her proof needs a single bound that works at every point. They’ve been over three drafts together. In advising her to borrow for another year, the professor allows that this would be “a considerable financial burden.”

How can someone so exacting about the proof be so casual about the cost? In this example the professor looks at her proofs every week. Because the professor never looks at what she does to pay for the instruction, no particular afternoon at the factory comes to mind.

“How’s she paying for school?”

“She works Saturdays.”

Ask again four weeks later. Same answer. She’s worked four more Saturdays.

Give them both her time card. Each can read off the dates and hours of all four shifts. She stops at the second one. She remembers looking at the clock at noon, working until she was sure an hour had gone by, then looking up again. It was a quarter past twelve.

“Ten hours,” she says. The professor reads the same line and says the same thing. She’s left out the business about the clock. The professor never had it in mind to leave out.

## Did Saturday enter the advice?

Suppose the student has now told the professor what those fifteen minutes were like. Compare two conversations in which the professor grants the same extension and recommends the same extra year.

| What the professor considers | First conversation | Second conversation |
| --- | --- | --- |
| Moving Monday’s deadline | That quarter of an hour | That quarter of an hour |
| Whether another year is worth the cost | Her first unaided proof | Her first unaided proof and that quarter of an hour |

After either conversation the professor could tell the story about the clock. The relation between questions and particulars differs in one place. Its two projections, the list of questions and the list of particulars, are identical.

In the first conversation the professor thinks of Saturday in granting an extension and gives it no thought in reckoning what school costs. Even “I have no idea whether the proof was worth that Saturday” would bring the two together. We have no grounds here for saying the professor assigned the pain zero weight or judged that some benefit cancelled it out.

## Could she have said no?

At eighteen she could subtract $60,000 from $80,000. She could imagine having to work Saturdays either way. What could she picture herself doing for the extra $20,000?

Take the first two Saturdays on her time card. Suppose the factory offers both shifts and pays her before the bill is due. After other expenses, her regular pay and the first Saturday’s wages cover the smaller payment. For the larger payment she needs the second Saturday too. She has no other way to make up the difference.

She might take both shifts either way, glad to put a little money aside if she can. The time cards would match down to the minute. Only under the smaller loan can she turn down the second shift and still pay on time. Knowing that she *could* have said no leaves open whether she *would* have.

Suppose she’d have turned it down. Now we can compare the work she’d do.

| Borrowing | Saturdays worked in those two weeks | What she pictured at eighteen |
| --- | --- | --- |
| $60,000 | First Saturday | Work on Saturday |
| $80,000 | First and second Saturdays | Work on Saturday |

Take the difference first and describe it. We get “work on Saturday.” Describe each arrangement first and take the difference between the two sets of descriptions. We get the empty set. There’s no new *kind* of work. She still has to go in again.

## Can we cross Monday off both lists?

She works the same hours on the following Monday under either loan. Cross Monday off and the whole difference appears to be Saturday.

Suppose her feet are sore by Friday night and it takes her two days off in a row before they stop hurting. With Saturday and Sunday off she starts Monday rested. With only Sunday off her feet hurt before she clocks in. Put that much on the two lists and try the subtraction again.

| Record | Appears only with the larger loan | Appears only with the smaller loan |
| --- | --- | --- |
| Dates worked | Saturday | Nothing |
| Date and how she starts the shift | Saturday sore, Monday sore | Monday rested |

**Part of what Saturday cost her happened on Monday.** We cancelled it when we decided that a date and a pair of clock readings made two shifts the same.

## What survives the subtraction?

In the first comparison we forget *which* Saturday. In the second we keep the date and forget *how she felt*. Now each list of detailed entries contains something the other lacks.

Let A be the set of entries under the smaller loan and B the set under the larger one. Group all the entries in A ∪ B by the description we keep. Write q for the map to descriptions. For a set of entries S, q(S) collects their descriptions, keeping each once however often it occurs.

- q(B ∖ A) describes the entries found only under the larger loan.
- q(B) ∖ q(A) keeps only descriptions that are new under the larger loan.

The second set is contained in the first. **A description disappears from the difference exactly when it occurs both on an entry in B ∖ A and on some entry in A.** The entry in A might survive unchanged in B, like the first Saturday. Or it might be gone from B, like the rested Monday.

This is the row calculation from the [five-case model](README.md). Put E = B ∖ A. A row contributes to the first set if *some* entry in it belongs to E and to the second if *every* entry does. Indeed, a nonempty row in A ∪ B that misses A lies entirely in B ∖ A. Pulling the two sets back to A ∪ B gives ¬K(¬E) and K(E) respectively. The gap consists of the mixed rows.

To make the operations agree, split each mixed row into entries in E and entries outside E. To get agreement **in both directions**, split each row according to membership in B ∖ A, A ∩ B and A ∖ B, dropping empty pieces. These are the coarsest refinements that work. After splitting, each piece lies wholly inside or wholly outside each difference we’re testing. Joining pieces of the same original row would leave a mixed row for at least one test.

## Who had the details to begin with?

We supplied the time card. We can erase dates from it to get “work on Saturday.” It would be a mistake to conclude that the eighteen-year-old arrived at those words by erasing dates from a week she could picture. She may never have pictured even one afternoon. With P standing for “Repayment will mean hard work,” the [first model](README.md) lets us record C(P) without supplying a single shift.

At eighteen she’s being asked to imagine a working life she’s yet to live. The work missing from the professor’s reckoning is going on now, out of sight.

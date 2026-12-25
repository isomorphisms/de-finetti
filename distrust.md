# How far does my distrust travel?

[Back to the candidate toposes](README.md)

Suppose I read [the camp director's signature](rounding.md#why-did-i-pay) and think, “Of course. Ann Arbor.” Later I meet someone whose only connection with the camp is that they once worked in the same town. Before this person has said a word, I am on guard.

Take my prejudice as the example. Ann Arbor here names a category in my thinking. I supply both the picture of a person who would do such a thing and the rule that an affiliation is enough to put a stranger in that category. The stranger has done nothing to earn my distrust.

**If I had come to the signature without my opinion of the town, would I still have taken it as an attempt to pass off an unearned degree?** I can say yes to that and still have to answer for what I did to the stranger.

## Did the encounter give me a fresh reason?

Keep the signature, both affiliations and the director's purpose fixed. Compare two ways I might come to my judgment. In one I would make the same accusation on reading the signature with the town covered up. In the other it takes my picture of the town to get me there. In both I now say that this is just what I expected and count the incident against the town.

Allow two starting grounds. Call the earlier impression of the town **a** and the wording of the signature **w**. Set aside a ground by asking how I would judge without relying on it. I can set aside the earlier impression while still knowing where the camp is.

Use four letters for the judgments I reach.

| Letter | What I think |
| --- | --- |
| A | I distrust the Ann Arbor category. |
| M | I take the signature as an attempt to mislead. |
| S | I distrust the signer. |
| T | I distrust the stranger. |

In both versions I make the following moves.

- **a → A**. I begin with my old impression of the town.
- **M → S** and **M → A**. I hold the attempt against the signer and count it against the town.
- **A → S** and **A → T**. I extend my distrust to each person through an affiliation alone.

An arrow records a move I make. I can be wrong to make it.

The only difference is what it takes to reach M. In the first version **w → M**. In the second **w ∧ A → M**. Start with the grounds retained. Add any judgment whose premises are present and repeat until nothing changes. This gives the least collection closed under the rules.

| Grounds retained | Wording suffices | Reading depends on A |
| --- | --- | --- |
| a, w | A, M, S, T | A, M, S, T |
| a alone | A, S, T | A, S, T |
| w alone | A, M, S, T | ∅ |
| neither | ∅ | ∅ |

With w alone in the last column, the accusation requires distrust of the town and that distrust now requires the accusation. Neither can get started. Try keeping yesterday's judgments and simply erasing A. The old accusation puts A straight back. I have counted a judgment that depended on my prejudice as fresh evidence for it.

**Without the dependency rule, today's list cannot tell me what survives withdrawal of a.** Any proposed operation on the list alone would have to send the very same list in the first row to two different lists in the third. In the [language of rows](README.md), a report of all four judgments leaves the answer to the counterfactual unsettled. As with the [two entries on the bill](rounding.md#one-rule-for-both-entries), the proposed answer varies within one row.

## Which challenges can get through?

For each judgment keep its **minimal supports**. A support is a set of starting grounds from which the judgment follows by the given rules. It is minimal if no proper subset suffices.

| Judgment | Wording suffices | Reading depends on A |
| --- | --- | --- |
| M | {w} | {a, w} |
| S | {a} or {w} | {a} |
| T | {a} or {w} | {a} |

For finitely many grounds and fixed rules with only positive premises, the minimal supports of a judgment tell us **exactly which withdrawals it survives**. A judgment survives exactly when at least one of its minimal supports remains intact. Indeed, we can replay its derivation from that set. Conversely, if it survives, discard retained grounds one at a time as long as the judgment still follows. Finiteness gives a minimal support.

This record is also recoverable from the answers if we may ask about every subset. Keep just the inclusion-minimal subsets for which the answer is yes. Thus two histories give the same answers to every such challenge exactly when their minimal supports agree, even if the order in which they arrived at their judgments differs.

Call a judgment **impermeable to a specified family of challenges** if it holds after every allowed sequence, including doing nothing. For cumulative withdrawals this gives an exact test. The judgment can be dislodged if and only if some allowed sequence removes at least one ground from every minimal support.

In the first version T survives either withdrawal in isolation. If I am allowed only one, it is impermeable. If I can make both in succession, it falls. In the second version withdrawing a suffices. As with the [covered rods](permanence.md#which-outcomes-count), it matters which operations I may combine. Here I test what my judgment depends on. The historical fact that I once distrusted somebody stays put.

## Refusing the generalization

Suppose I stand by my judgment of the signer. Can I withdraw grounds in a way that keeps S and drops T?

If I may keep any subset, I can do this **exactly when some minimal support for S contains no minimal support for T**. Such a support can be kept on its own. Conversely, from any successful choice shrink to a minimal support for S. Removing premises cannot bring T back under these rules.

In the table S and T have identical supports in each version. No choice of grounds will do. But I can keep both grounds and refuse just the step A → T. I still condemn the attempt, distrust the signer and retain my opinion of the town. The stranger loses the presumption against them without having to prove anything to me. I have made no finding that they are trustworthy.

I can give a perfectly accurate account of what the signer did and still owe the stranger an explanation for what I did. The calculation locates the step I would have to defend.

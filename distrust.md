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

With w alone in the last column, the accusation requires distrust of the town and that distrust now requires the accusation. Neither can get started. Keeping yesterday's accusation when I erase A would put A straight back. That would change how I treat the accusation.

**Without the dependency rule, today's list cannot tell me what survives withdrawal of a.** Any proposed operation on the list alone would have to send the very same list in the first row to two different lists in the third. In the [language of rows](README.md), a report of all four judgments leaves the answer to the counterfactual unsettled. As with the [two entries on the bill](rounding.md#one-rule-for-both-entries), the proposed answer varies within one row.

## Did my prejudice get any harder to dislodge?

Try crossing out **M → A**, the step where I count the incident against the town. In the last column it makes **no difference to any row**. I can only arrive at the accusation after I already distrust the town. By then the rule gives me something I have. A hundred more signatures that I read the same way would have the same defect.

To test whether a rule ever changes the list, leave it out and run the remaining rules to completion on each allowed set of grounds. Look for a case where **all its premises are available and its conclusion is missing**. Putting the rule back changes at least that conclusion. If no such case exists, every result already satisfies the rule. Each is still the least closed result when we put it back.

For example, I could hear the director say, “I put Ph.D. first so parents would think I already had it.” Suppose that suffices for M even with my old impression set aside. Now deleting M → A does make a difference. With the rule I get A, M, S and T. Without it I get just M and S. Both times I judge the director's choice dishonest. Only once do I carry that judgment over to the stranger.

### What I remember next summer

Go back to the last column, without the director's admission. Someone asks me to name an occasion that justifies my opinion of the town. I can give a date, describe the camp and quote the signature exactly. I may have forgotten that it took my opinion of the town to read it that way.

Compare two ways of remembering. In one I can recall *that I made the accusation*, and I check its grounds when I use it again. In the other I put *the accusation itself* among my starting grounds whenever I reach it on first reading. I will use that entry even if I later set aside the old impression. After setting aside a I recompute the list from whatever grounds remain, including the email if I have read it. The table gives my final judgments.

| Order of events | Check the grounds again | Accept the remembered accusation as a premise |
| --- | --- | --- |
| Read the email, then set aside a | ∅ | A, M, S, T |
| Set aside a, then read the email | ∅ | ∅ |

Both orders leave me with the same email. In the top right I saved M while I still held A. The saved M now gives me A back and A reaches the stranger. In the bottom right I never made an accusation to save. **The order matters only under the second way of remembering.**

Before the encounter, withdrawing a removed T. Afterwards the same withdrawal can leave T in place. This is one sense in which my prejudice got stronger without my learning a single thing about the stranger. I could still reopen the question of how I arrived at M.

Take either the director's admission or my saved accusation as a standing reason for M. Then **every withdrawal of the original grounds a and w gives the same list in both histories**. M alone supplies all four judgments. To tell the histories apart I need a different question. Whose words did I write down?

## Which challenges can get through?

For each judgment keep its **minimal supports**. A support is a set of starting grounds from which the judgment follows by the given rules. It is minimal if no proper subset suffices.

| Judgment | Wording suffices | Reading depends on A |
| --- | --- | --- |
| M | {w} | {a, w} |
| S | {a} or {w} | {a} |
| T | {a} or {w} | {a} |

These are the supports in the original calculation. In the top right of the memory example I have effectively added a new ground, the saved accusation, which suffices on its own for T.

Fix a finite stock of grounds and rules with only positive premises. **A judgment survives a withdrawal exactly when at least one of its minimal supports remains intact.** Indeed, we can replay its derivation from that set. Conversely, if it survives, discard retained grounds one at a time as long as the judgment still follows. Finiteness gives a minimal support.

This record is also recoverable from the answers if we may ask about every subset. Keep just the inclusion-minimal subsets for which the answer is yes. Thus two histories give the same answers to every such challenge exactly when their minimal supports agree, even if the order in which they arrived at their judgments differs.

Call a judgment **impermeable to a specified family of challenges** if it holds after every allowed sequence, including doing nothing. For cumulative withdrawals this gives an exact test. The judgment can be dislodged if and only if some allowed sequence removes at least one ground from every minimal support.

Return to the original two readings. When the wording suffices, T survives either withdrawal in isolation. If I am allowed only one, it is impermeable. If I can make both in succession, it falls. When the reading depends on A, withdrawing a suffices. As with the [covered rods](permanence.md#which-outcomes-count), it matters which operations I may combine. Here I test what my judgment depends on. The historical fact that I once distrusted somebody stays put.

## Refusing the generalization

Suppose I stand by my judgment of the signer. Can I withdraw grounds in a way that keeps S and drops T?

If I may keep any subset, I can do this **exactly when some minimal support for S contains no minimal support for T**. Such a support can be kept on its own. Conversely, from any successful choice shrink to a minimal support for S. Removing premises cannot bring T back under these rules.

In the original table S and T have identical supports in each version. No choice of grounds will do. But I can keep both grounds and refuse just the step A → T. I still condemn the attempt, distrust the signer and retain my opinion of the town. The stranger loses the presumption against them without having to prove anything to me. I have made no finding that they are trustworthy.

I can give a perfectly accurate account of what the signer did and still owe the stranger an explanation for what I did. The calculation locates the step I would have to defend.

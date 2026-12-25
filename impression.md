# How could I be wrong about a face I couldn't have drawn?

[Back to the candidate toposes](README.md)

In the course of a correspondence I formed a fairly specific idea of a face. There was no exact portrait. I left open the possibility that I might find my correspondent much plainer than I expected. When I finally saw the face, I was astonished at how beautiful it was. I knew perfectly well whose face it was. Still, that wasn't who I thought I'd been talking to.

In what sense had I been wrong?

Let P mean “I will find this person much plainer than I expect.” Leaving P open gives us [non-exclusion](README.md), ¬K(¬P). Even if I go further and affirm C(P), it doesn't follow that a much plainer face would **fit** my impression. I can entertain the possibility that my impression is wrong.

In the other direction, I can recognize a mismatch on seeing a face without having ruled it out beforehand. The surprise concerned my sense of the person. Would an equally beautiful face with a different expression have had the same effect?

## An experiment we didn't do

Suppose we could compare different first glimpses of the same photograph with the same earlier impression. Imagine these answers.

| What I see | Does it fit? |
| --- | --- |
| Eyes alone | Yes |
| Mouth alone | Yes |
| Eyes and mouth together | No |

Perhaps it's the way the mouth smiles while the eyes don't.

Try to account for the three answers by a single hidden portrait. Suppose a glimpse fits when the portrait agrees with the photograph on every visible detail. The first answer requires agreement at the eyes. The second requires agreement at the mouth. That settles the third answer the wrong way.

The test depends on how we divided up the face. Give the portrait a further entry for *the expression*, visible only when both regions are shown, and a single portrait can again account for all three answers.

## How many portraits would the first rule require?

Return to a fixed finite list of details. A **view** is any subset of them. Count the blank view as fitting. For this one photograph, record just the set of details on which a comparison portrait agrees with it. Call this its **agreement set**. Allow any subset as an agreement set.

Now allow several portraits. A view fits if at least one portrait agrees throughout that view. We can change portraits between comparisons. Within a comparison the same portrait must do all the work.

**Which of the recorded fits can one portrait explain together?** Take their union. If it contains a view already judged to conflict, no one portrait can do it. Otherwise the union itself works as an agreement set. Unasked questions put no constraints on this test.

To find the minimum number of agreement sets, divide the recorded fits into as few groups as possible, keeping each group's union free of recorded conflicts. Each group supplies one agreement set. Conversely, given a representation, assign each recorded fit to any one portrait that accounts for it. The resulting groups pass the test.

Take just three details. Suppose we know only that the eyes, mouth and jaw each fit separately and the whole conflicts. Any two of those fits can share a portrait, but all three cannot. Two agreement sets suffice. Now suppose we also learn that **each pair fits**. We need three agreement sets. Any two distinct pairs together contain the whole, so they must be assigned to different portraits.

## When does a representation exist?

The comparison rule implies a law that a judgment about an expression might well violate.

> If a view conflicts with the impression, every larger view conflicts too.

Equivalently, hiding details preserves fit. A mouth that looks wrong in isolation and right in the context of the eyes would break the law. There is also a difficulty in testing it. Once I've seen the eyes I may remember them even when they're covered up.

**A recorded conflict inside a recorded fit is the only obstruction to a representation.** If no recorded conflict lies inside a recorded fit, put each recorded fit in a group by itself. That already gives a representation.

If we had answers for every view and the law held, we could say more. A fitting view is **maximal** if showing any more would spoil the fit. Every fitting view lies inside a maximal one since there are only finitely many details. Take the maximal fits as agreement sets. They account for every fit and admit no conflict.

Conversely, the portrait accounting for a maximal fit must agree on at least that view. Its entire agreement set fits by the same portrait, so maximality forces equality. **Every representation must include all the maximal fits.** For instance, if the whole conflicts and hiding any one of n details restores fit, the n ways of leaving one out are exactly the agreement sets we need.

We constructed the sets after seeing the photograph. Nothing in the construction requires that anyone ever imagined even one exact portrait. Realizing the agreement sets as actual faces would be a further problem. On a finite collection, any choice of strictly positive weights would give the same answers if we tested whether the matching portraits had positive total weight. The judgments supply no ratios between those weights.

With only the original mismatch, any proper subset of the details would work as a single agreement set. The interesting test comes when we ask what else would have looked right.

[Which details have to be seen together?](covers.md) works out what follows when some comparisons have never been made.

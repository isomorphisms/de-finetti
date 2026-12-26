# Can I put those answers on one order?

[Friday's booking](time-to-think.md) · [Candidate toposes](README.md)

I ask the office, “Can I book A if A's customer calls?” Yes, put down A at eight. “Can I book B if B's customer calls?” Yes, put down B at eight.

I hand in the two instructions on one sheet. The clerk hands it back.

Ask which bookings are available under any one report and both offices give the same answer, whether they accept conditional orders or require an unconditional booking. We can recover exactly which divisions of the cases let us put the answers together. Then we can ask how late we can still do it.

## Which distinctions can I act on?

Try three reports. A calls, B calls or neither calls. The form has two boxes. One says “somebody called” and the other says “nobody called.” I can write either job in either box.

| Accepted order | A calls | B calls | Neither calls |
| --- | --- | --- | --- |
| AAA | A | A | A |
| AAB | A | A | B |
| BBA | B | B | A |
| BBB | B | B | B |

I can use the distinction “somebody called” to combine **any two** accepted orders. Use the first order if somebody calls and the second otherwise. The first two entries still agree. I can't do this with “A called.” Take AAA when A calls and BBB otherwise. The resulting ABB is refused.

Fix a finite nonempty set R of reports and a nonempty set F of plans I can put into effect. Each plan gives one booking for every report. For a set S of reports try this test.

> For every pair of plans in F, use the first on S and the second outside S. Does the resulting plan belong to F?

Let D consist of the sets that pass. The test asks what I can arrange before learning the report. It says nothing about my reasons for the choice.

* The empty set and R pass. Interchanging the plans gives the complement rule.
* If S and T pass, first combine the plans on T. Use that combination on S and the second plan elsewhere. The result uses the first plan on S ∩ T and the second elsewhere.
* Taking complements gives unions. Since R is finite, D is a Boolean algebra and a topology.

Group together reports that give the same answers to every test of membership in a set in D. Each group belongs to D. Pick one report from the group and intersect all members of D containing that report. Complements ensure that this excludes every report outside the group.

**These groups give the finest partition on which we can choose the pieces of an order independently.** Pick an accepted plan for each group. Starting with any accepted plan, replace it on one group at a time. Each replacement passes the test, so the finished order is accepted. Conversely, if the pieces of some partition can be chosen independently, each piece passes the test by using the second plan on all other pieces. Each piece must therefore be a union of our groups.

Give me one more order, ABB. I can now favor A when A calls and B otherwise. But I can no longer freely combine orders on “somebody called.” Use ABB for a call and AAA for no call. We'd need ABA, which is missing. Nor can we separate the two callers freely, since we still can't put B first for A's call and A first for B's. All three reports now belong to one group.

Every combination I could make yesterday is still available. The independence test fails today because it has to work with the new order too.

## What would a sheaf assume?

Return to the original four orders. Cover some boxes on each form. For any set U of reports, keep the answers on the visible boxes U that occur together on some accepted form. In general these are the restrictions to U of the plans in F. Covering up more boxes gives the restriction maps of a presheaf. Hiding boxes in two steps has the same effect as hiding them all at once.

On the opens in D these data form a **sheaf**. Suppose the answers given on the pieces of a cover agree wherever they overlap. Each group in the covered open lies wholly in some member of the cover. Choose an accepted plan giving the answers on that member and use it on the group. Fill in groups outside the open arbitrarily from F. Independence gives a single accepted plan. Its restriction to the open is unique because every box there was specified.

Among topologies closed under complements, D is the finest one for which this works. For any open S in such a topology, S and its complement cover R. Take the answers from one plan on S and another on its complement. They agree on the empty overlap. Gluing them is precisely the test for S.

We need the qualification about complements. Take two reports and only AA and BB. Make just the first singleton open along with the empty set and the whole space. Every cover of a nonempty open includes that open, so gluing holds. The other singleton works equally well on its own. Make both open and gluing would require AB. There is no finest topology here if we allow all topologies.

In the three-report example the groups are {A calls, B calls} and {neither calls}. If instead we declare each report open and insist on gluing all the same one-box answers, we get **eight** orders. Four of them the clerk would refuse. Being able to tell the callers apart is a poor reason to grant me the power to treat them differently.

## At what time did I have those choices?

Go back to two callers. Each row describes one arrangement I can secure at eight, including anything I sign then. Both reports remain possible. In these examples a singleton means I've already committed to that booking. In a cell marked {A, B} I've left that case blank and have the promised paid half hour to choose either job on my own authority.

We have to check those working conditions separately. Thirty seconds to choose at ten would give the same two possible bookings. So would having to file a provisional order and getting half an hour to revise it by phone.

| What I did at eight | A calls | B calls | Whole plans this row permits |
| --- | --- | --- | --- |
| Filed a binding order favoring the caller | {A} | {B} | AB |
| Left A's case open, committed to B otherwise | {A, B} | {B} | AB, BB |
| Left B's case open, committed to A otherwise | {A} | {A, B} | AA, AB |
| Kept the whole decision open | {A, B} | {A, B} | AA, AB, BA, BB |

A row permits the product of its cells. To carry out a plan I need the indicated booking available in each case. That suffices because exactly one report will arrive and I get to see it before making any remaining choice. For the plans available at eight we take the **union of these products over the rows actually offered**.

An office accepting all four binding orders has four rows, each with a single fixed booking in each cell. An office allowing me to defer the entire decision needs just the last row. Both give the full set of plans and hence the same D. The union has forgotten when my choice expired.

Suppose the office offers only the two forms in the [refund dispute](time-to-think.md#what-would-i-put-in-writing), with either job allowed in the box I fill in early. This gives four rows. Each whole plan occurs twice. Each report has two rows in which both bookings are still open. **No row leaves both bookings open under both reports.**

For each report, list the arrangements I can secure at eight that honor the term in that case. Check the absence of a required early booking, the time, the pay and the authority to decide. The term is met exactly when the lists have a common member. A successful claim by the college can name one row. To refute it given a complete table, cross out each row with a report under which it fails.

There is no fixed number of reports we can check together and safely stop. For any number of reports greater than one, require me to settle exactly one case at eight. Let me pick the case and the booking. I can leave any proper subset of cases open by settling a case outside it. I can implement every whole plan by entering its answer in the required box and following it later on the remaining cases. I can never wait on all cases.

The [career example](https://github.com/isomorphisms/de-finetti/blob/9f75fdd09aa8c6a7c01c8fac92ca160928395879/career-continuations.md) asks that we follow one person through the degree and the placement. Even after we follow the right person, we can still give the student a privilege on paper by letting them sign a different form at eight according to what happened at ten.

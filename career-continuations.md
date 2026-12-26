# Can I get the experience after I buy the degree?

[Back to the candidate toposes](README.md)

A student can pay for the degree. To get the job, she also needs a year of experience that the employer will count. The college says every hire has the degree. She asks where she can get that first year.

Suppose the college publishes the counts for every move between consecutive columns, separately for each year. Here are two ways the same figures could arise. Each row follows one person. In this invented example only the paid placement supplies the experience the target employer recognizes.

| College | Before the degree | Graduation | First year | Second year |
| --- | --- | --- | --- | --- |
| A | Prior internship | Degree | Paid placement | Target job |
| A | No internship | Degree | Other work | Other work |
| B | Prior internship | Degree | Other work | Other work |
| B | No internship | Degree | Paid placement | Target job |

Both colleges report one graduate from each background, one move from the degree into each kind of work, one placement leading to the target job and one person staying in other work. Even separate transition matrices for each date agree. Yet **did anyone who came in without an internship get the job?** At A, no. At B, yes.

At A, start with the second student and follow her to graduation. Switch to the first student for the placement and the job. The records join on paper because both say “Degree.” The resulting person never appears in A's records.

As observations, the rows answer a question about two past cohorts. Now suppose each college specifies its rows and their prefixes as the **complete set of permitted paths** through the second year. Then at A the degree is necessary for the target job, a successful path exists, and a student entering without an internship can pay for the degree with **no permitted continuation to the job**. All three statements hold together. The college collects tuition on either path.

## How much can the published counts tell us?

Keep one graduation cohort, one deadline and complete follow-up. Count people once. Among the n graduates, let a be the number entering without internships and b the number reaching the target job. Write x for the number in both groups. Given just these two totals and n,

> max(0, a + b − n) ≤ x ≤ min(a, b).

At most n − a hires can come from the graduates who had internships. The rest must come from those who had none. And x can exceed neither the size of that group nor the number hired. To see that **every integer in the interval works**, put x hires among the a graduates without internships and the other b − x hires among the n − a graduates with internships. The bounds are exactly the conditions for both choices to fit.

If 28 of 40 graduates entered without internships and 12 took target jobs, **anywhere from zero to all twelve** of those jobs could have gone to the 28. Request the linked count x. No names are needed. If the decision precedes enrollment, also ask how many comparable entrants failed to reach graduation. They are missing from the denominator here.

## What has to be remembered at the degree?

Write a history as a word of events in the order they happen. Include who acts. Applying, being offered a placement and having that placement recognized by a later employer can be separate events. The degree and the year of experience belong to **one succession of events**.

Fix a set H of admitted finite histories, including every prefix of each history. Mark the histories G ⊆ H at which the specified goal holds. The events might record dates, payments and terms. Fix their meaning before comparing two accounts.

For an event sequence u, the operation on histories appends u wherever the resulting history is admitted. Following u by v acts just like appending uv. Indeed, whenever huv belongs to H, so does its prefix hu. Thus the partial transformations compose associatively, including when the composite has empty domain. The empty sequence ε acts as the identity. This gives a monoid, or a semigroup if we only require composition. Repeating one fixed transition matrix plays no part in the construction.

For a history h, keep two sets of possible suffixes.

- D(h) = {v | hv ∈ H} records everything one may go on to do or undergo.
- L(h) = {v | hv ∈ G} records the continuations ending at the goal.

At A under the complete rules, after “no internship, degree,” D still contains a year of other work while L is empty. Trying to append the placement there is inadmissible. Finishing the degree was admissible. An unavailable step and an available step with no successful continuation are different failures.

The five-year requirement gives a test even without a deadline. Suppose the worker starts with zero recognized years. Every job that adds a recognized year requires five recognized years to enter. All other activities leave the count at zero. Then it stays zero after every finite history, by induction on its length. A single employer that credits a different occupation can break the induction. That is a specific exception worth searching for.

After an admitted sequence u we can compute both new sets directly from the old ones. For example,

> L(hu) = {v | uv ∈ L(h)}.

The same formula holds for D. This operation is the **left quotient** by u. It removes an initial piece from the continuations beginning with that piece. The whole word uv supplies the check, so two stages of updating agree with one update by their concatenation.

**When may a graph put two histories at the same vertex?** Suppose a vertex must answer, for every proposed finite continuation, whether it is admitted and whether it ends at the goal. Two histories can share a vertex exactly when their pairs (D, L) agree.

If the pairs differ, a word in one set and absent from its counterpart gives a question the vertex would have to answer both ways. If the pairs agree, the quotient formula gives identical pairs after any common next event, and D says which events are admitted. We can therefore use the distinct pairs themselves as vertices. This is the coarsest grouping that preserves those answers. There may be infinitely many vertices. A different goal can require a different grouping.

[Does the same grouping preserve a law for assisting and leading?](career-assignments.md) The two questions can come apart in either direction. [Shift rotations](career-rotations.md) give a test for how much more history to keep when the rules restrict the order of assignments.

The [presheaf on observation histories](permanence.md#presheaves-on-histories) has arrows from extensions to prefixes. Use the same convention for career histories. Put at each h the set of all pairs (A, B) of sets of event words with B ⊆ A. Along the arrow from hu to h, restrict both sets by left quotient by u. The identity and composition checks above give a presheaf. The pairs (D(h), L(h)) form a compatible section. Here a restriction can make a new **immediate** move available. For instance, the one-letter word “placement” may first appear after “degree” has been removed from the front of “degree, placement.”

## Can I last until the first paycheck?

Consider the last tuition payment and the start of a paid placement. A worker has $1,000. The school takes $600. Rent is $700. The first check is $900. Suppose there is no borrowing, no late payment and no other cash flow during this stretch.

| Order of events | Cash after tuition | After the next event | After all three |
| --- | ---: | ---: | ---: |
| Tuition, paycheck, rent | $400 | $1,300 | $600 |
| Tuition, rent, paycheck | $400 | $300 short | Cannot complete |

Both schedules promise the same pay and the same recognized experience. Both have a net change of −$400. One requires $600 to start and the other requires $1,300. The missing fact for this worker is the **date the first check clears**.

There is a small semigroup calculation behind this. For a stretch u of fixed cash flows, keep the change in cash Δ(u) and the least opening balance R(u) that covers every payment as it comes due. Include the starting instant, so R(u) is at least zero. A receipt of $900 gives the pair (900, 0). A payment of $700 gives (−700, 700).

> Δ(uv) = Δ(u) + Δ(v)
>
> R(uv) = max(R(u), R(v) − Δ(u))

An opening balance must cover u. After u, that balance plus Δ(u) must cover v. Those two conditions are sufficient as well. Grouping three stretches either way gives the largest of R(u), R(v) − Δ(u) and R(w) − Δ(u) − Δ(v). The empty stretch has pair (0, 0).

For a worker with balance b, keep just the successful continuations v in L(h) with R(v) ≤ b. The same update still works. After an affordable u the new balance is b + Δ(u), and R(v) ≤ b + Δ(u) is exactly the remaining condition for uv to be affordable. A higher balance can make it possible to turn down today's shift and wait for the next intake. Money enters here as an amount due on a date. No weight has been assigned to the possibility of being hired.

## Did another year on this ladder close a way out?

There is a trap in comparing all destinations reachable before and after a move. If I can go from a position to a second one and then reach a destination, I could reach that destination from the first position by taking the very same steps. With unrestricted path lengths the inclusion is automatic. Even a strict loss could consist solely of the position I just left.

Instead start at a fork. Compare another year in a lab with a year commissioning equipment, on the **same date**, with the same application deadline. Suppose the worker previously had neither kind of experience and meets all other conditions. A shop counts only the commissioning year. A research opening counts only the lab year. Neither set of openings for which the worker meets the conditions contains the other. Whether real employers use either rule needs evidence.

The question determines what to retain.

- A law firm's name might qualify someone for a referral within one practice. Which other practice honors it? A move into work that disregards the name can be available even when no transfer of rank is available.
- Suppose the only job after each year washing dishes is another year washing dishes. Hold that sequence fixed and let real hourly pay fall each year in one account and rise in another. A single occupational loop describes both. To ask whether the worker can get ahead, specify a pay target or record the wage at each date. Declining pay is an assumption in the first account.
- If the people hired this year choose next year's hiring committee, their choice can change which work will count. A department can keep rewarding the research its incumbents do without ever asking whether it helped a worker decide which course to pay for. Testing that claim calls for the committee's decisions and the effect on workers separately.

## What would settle the student's question?

A successful suffix can contain “the employer says yes.” The applicant cannot perform that event. Even if someone has followed the whole path, the employer might also be allowed to refuse an identical application.

Think of the three-point line. The league specifies the line before the shot. Once the basket satisfies the rule, every permitted ruling credits three points. For a hiring rule, ask what the employer must do once the applicant satisfies the written conditions. If an interview is mandatory but both hiring and declining are permitted, the rule secures an interview. To use this test, require that some response is due and count silence or expiry as an outcome whenever the institution can leave the applicant waiting.

For an actual search the available records are partial. A missing route in those records leaves the question open. A rule may exclude one route for one intake. Someone may also be unable to imagine going that way, or may feel certain that they could. Keep the [experience C(P)](README.md) independent of the records and the rules.

[Would a welding certificate change the answer for a diesel mechanic?](https://github.com/bl4ckb4ll/blackball/blob/bfa00683c942e4c958cde3580a982613b8a0ee33/employers/michigan-trades/experience/README.md) holds the work history fixed and changes one certificate against the same captured ads. One employer already counted the diesel work. Another expressly allowed the certificate in place of experience. A third preferred certification while retaining its experience requirement. This answers one question before payment. Which certificate a particular school supplies, whether the opening remains available and whom the employer hires require further evidence.

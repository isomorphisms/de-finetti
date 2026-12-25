# How long can she keep it up?

[Back to the candidate toposes](README.md)

An enslaved woman picks more cotton on Monday than she has ever picked in a day. The overseer makes Monday’s weight her daily minimum.

Take this as a thought experiment. Stop at the word *can* in “Now I know she can do it.” On Tuesday morning she has Monday’s work behind her. How do we carry Monday’s answer over to a day that begins like that?

Write R for reaching Monday’s weight and F for falling short. Suppose the only two records admitted for Tuesday and Wednesday are RF and FR. She can reach the weight on Tuesday. She can reach it on Wednesday. If she reaches it on Tuesday, she can’t reach it on Wednesday.

Set that example aside and give the overseer a much stronger premise. For **every** finite stretch of days, however long, he has a yes to “Can she reach that weight on all of them together?” He even has an answer to every question about which days in that stretch can go together. Is there still anything to decide about keeping it up indefinitely?

## A proposed reading of “could”

Take an unlimited succession of working days as an idealization. A complete record has one letter for each day starting Tuesday. Let W contain every such string. This tells us what we can write down. We have yet to say which strings anyone would take seriously.

The [first model](README.md) gives us an affirmative report C(P) for one claim P. Try extending it to **all** claims at once. Fix a speaker and an occasion. Pick a set L of complete records. Give a yes to a claim P exactly when some record in L satisfies P.

> C(P) holds exactly when L ∩ P ≠ ∅.

Call such a record a *witness*. A single witness has to do all the work within one claim. That is why the two separate answers for Tuesday and Wednesday didn’t suffice. In using this rule we have already assumed that the speaker’s answers can be accounted for by complete records. We can test that assumption.

Suppose we learn the first few letters. Let U be the row of all records in W beginning that way. Try answering “Given that start, could P hold?” by testing C(U ∩ P). This assumes that learning the start simply discards witnesses. As before, K(P) on this row means U ⊆ P.

## The same answer tomorrow morning

Compare two choices of L.

| Records admitted | Can she reach the weight for any specified number of days running? | Can she reach it every day indefinitely? |
| --- | --- | --- |
| Only records with finitely many R’s | Yes | No |
| All records | Yes | Yes |

Take any finite beginning, however irregular, and follow it by F’s forever. That gives a witness in the first set. So **every question that depends on finitely many days has the same answer in both accounts**. For scattered days, copy the record through the last day mentioned. The argument still works after learning the results of any finite number of days.

In particular, after any run of R’s, both accounts admit another R. In the first account, each witness has a last R if it has any. No day can be identified from the finite record as the last one.

Hold W and every observation fixed. After a run of R’s, neither account gives certainty either way about an unbroken run forever. Only the second gives the affirmative C. The “No” in the first row means an absent affirmation. Conclusive exclusion would require the observed row itself to contain no unbroken run. A single observed F would do that.

## What the answers determine

For each finite beginning, collect all records that start that way. Call this set a *cylinder*. The empty beginning gives all of W. Suppose we have a table of answers for every cylinder. Can any L give those answers?

There is one test. **A beginning must get a yes exactly when at least one of its two one-day extensions gets a yes.** Any witness for RF, for example, must witness RFR or RFF. A witness for either longer string works for RF.

That suffices. Keep a record if every finite beginning of it got a yes. Call the set left over D. Start from any yes. All its shorter beginnings got a yes. Append R if that keeps a yes, otherwise append F. Repeating this gives a record in D that witnesses the original yes. A rejected beginning has no witness in D by construction.

So D itself gives the table. Every witness in any L giving the table survives the test for membership in D. Thus D is the largest such L.

Take the cylinders as basic open sets. Two intersecting cylinders are nested, since one beginning must extend the other. A record belongs to the closure of L just when every cylinder around it meets L. So **D is the closure of L**. Two sets give exactly the same table if and only if their closures agree.

The inference from “every beginning has a witness” to “the complete record is a witness” holds for all records exactly when L is closed. In the first account above it would add even the record consisting entirely of R’s.

## Which questions are settled?

Fix the table. We want to know how C(P) varies as we try **all** sets of witnesses giving this table. Cross out the records outside D first.

| What is left of P | Answer to C(P) |
| --- | --- |
| Nothing | Forced no |
| Includes all the survivors of at least one cylinder answered yes | Forced yes |
| Some survivors, but no such whole piece | Either answer fits |

For the middle row, every set giving the table has to supply a witness in that cylinder. All its witnesses lie in D, so that one must satisfy P.

For the last row, take D itself to get a yes. Now erase **every** record satisfying P. Each yes cylinder still contains a witness, and no new yes can appear. This gives a no with exactly the same table.

In topological terms the middle row asks whether P ∩ D has nonempty interior **relative to D**. Suppose the only beginnings affirmed are strings of R’s. Then D consists of just the unbroken run. Its singleton has empty interior in W, yet the table forces a yes to that very record.

With the original table, every beginning is affirmed. A yes for F on the first day forces a yes to “Could she fall short at least once?” It leaves open whether she ever does. Even the whole table leaves open the answer to “Could she go on forever without falling short?”

Try keeping only the forced affirmations. Divide the records into those with finitely many R’s and those with infinitely many. Every beginning extends both ways, so neither half gets a forced yes. Their union does. Every individual choice of witnesses giving the table affirmed at least one half.

[What would a disjunction law commit us to?](disjunction.md) works out what we assumed in requiring witnesses.

## “Now I know she can do it”

Come back to Monday night. Could seeing the weight on the scale have given the overseer his **first** affirmative sense of a possibility?

For this comparison start the strings on Monday and name a weight in advance. Let P say that she reaches it on Monday. Keep that claim fixed through the weighing. Under the proposed update, a yes after the weighing requires a witness in L ∩ U ∩ P. That same witness was already in L ∩ P. **Discarding witnesses can never give a first yes.** If he sees something he had no witness for, L ∩ U is empty and the rule can’t even affirm what he just saw.

Suppose we insist that whatever the observation settles affirmatively, he can at least experience as possible. For each permitted row U this requires L to meet U. Just try the claim U itself. Conversely, a witness in U works for every claim settled affirmatively there.

If every finite beginning is an admissible observation, this requirement says that L is dense in W. Both choices in the table pass. Require L to be closed as well and we get L = W. Now C(U ∩ P) says exactly that U meets P, which is [mere non-exclusion](README.md). We have lost the distinction we started with.

There are two questions to put to the overseer. Did he first see how she could reach a weight he had already named? Or did the number on the scale give him the idea of asking for that much **every day**? In the first case our update fails. In the second we have changed the question.

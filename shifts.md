# Either of us could have had that shift

[Back to the candidate toposes](README.md)

Two mechanics lose their jobs when a plant closes. Both can still do the work. Both call the same friend at a diesel shop. He puts Ann on Friday's schedule. On Saturday Ben asks for grocery money.

“He could have worked yesterday. I could have put him on myself.”

Suppose the friend is telling the truth. **Whose choice does that establish?**

## Change the schedule

The shop has one paying customer on Friday and needs one mechanic. The friend may choose either one. Each mechanic needs a day's pay for groceries and has no other source that week. Had the friend picked Ben, Ann would be asking for the money. We changed only the friend's decision.

Consider a fund that refuses help to anyone for whom there was *some* possible schedule with paid work. Whichever name the friend writes down, the fund turns away the person he left off. The fund uses the friend's power to offer Ben the shift as grounds for denying Ben groceries when the friend passes him over.

Give the shop a second job. Suppose now it can employ either mechanic alone or both together. Ben can earn the money **without taking Ann's place**. Each mechanic's possible pay records are unchanged.

| Possible payrolls | Can Ann get paid? | Can Ben get paid? | Can both get paid? |
| --- | --- | --- | --- |
| Ann alone, Ben alone | Yes | Yes | No |
| Ann alone, Ben alone, both | Yes | Yes | Yes |

## How much can separate inquiries miss?

For each mechanic take the set of schedules that pay that mechanic. A group can all get paid together exactly when those sets have a common element. Every subgroup can use the same schedule. So the groups that pass this test form a **simplicial complex**, the nerve of the family of sets of schedules. In the table the two vertices stay put and an edge appears.

Try asking about every pair. With three mechanics and places for any two, every pair passes. The triangle has all three sides and no interior.

Take any finite crew of at least two. One shop can schedule any subset except the entire crew. Another can schedule any subset at all. Both can leave the shop idle. **On every proper subset of the crew the possible pay records are identical.** To realize any pattern of paid and unpaid names on that subset, schedule just its paid members and leave everyone else off. Yet only the second shop can pay the whole crew at once.

## Give Ben the choice

Even a complete account of who can work together loses something. Return to one job, with Ann ready to take it. The friend will consider Ben only if Ben calls, and can still choose Ann. Compare this with an arrangement in which Ben knows he has first refusal until noon. If he turns the job down, Ann takes it. In both arrangements the possible payrolls are exactly {Ann} and {Ben}.

| Who decides? | What Ben can do before noon | Who can get paid after that act? |
| --- | --- | --- |
| Friend | Call and ask | Ann or Ben |
| Friend | Stay silent | Ann |
| Ben | Accept | Ben |
| Ben | Decline | Ann |

Ben *might* get paid if his name occurs anywhere in the last column for his arrangement. He can *secure* pay if he can pick a row in which every outcome pays him. Only the second arrangement gives him that power.

Now cut the phone line in the first arrangement. Ben has no other way to reach the shop before noon. **He loses his only chance at the job. Every guarantee he had about Friday's payroll survives.**

A goal here specifies which payrolls are acceptable. An act secures the goal if all its possible outcomes belong to that set. Every goal secured by calling is also secured by silence, since silence leaves only Ann on the payroll. An account of Ben's powers that records every goal he can secure can omit the phone call altogether.

For any finite table of acts with nonempty sets of outcomes, discard duplicates and any set that strictly contains another. The remaining sets are exactly the minimal goals the worker can secure. Each is secured by its own act, and any goal the worker can secure contains one of them, by descending through the finite table. So we can recover every guarantee from this shorter list and recover the list from the guarantees.

Suppose the fund requires Ben to ask for work if he can reach the shop. We have just thrown away the very act it asks about.

Let P mean “Ben will get the shift.” The scheduling table alone leaves open whether he experienced this as a live possibility, [C(P)](README.md). And the shop could close, taking the job with it while leaving Ben perfectly able to repair the engine.

[“Can I have sixty dollars for groceries?”](asking-for-money.md) changes the arrangement at the family store while keeping the payroll fixed.

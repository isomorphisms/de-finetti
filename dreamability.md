# When did I start dreaming of a shop?

I keep picturing a man walking into a hardware store with a broken hinge wrapped in a paper towel. He opens it on the counter. I can see myself leaning over it with him. Sometimes it’s my partner at the counter and I’m looking on from the back.

One day I find myself thinking about the **next** man who comes in with that hinge. By then we’d have a bin of them. Whoever had to tell the first man we didn’t carry it would get to decide what goes in the bin.

Have I just worked out another detail of the shop? Or did I only now imagine a place where listening to somebody could change what we stock?

This is an invented waking dream. Leave the prospects of opening the store aside. Even the question “Could I run it?” can wait. There is something to investigate before fixing a proposition P for the [experience of possibility](README.md).

## Change the person at the counter

Suppose I hear the complaint and I choose the stock. That scene would suit either of these dreams.

* I’ve spent years taking orders. At my store I get the last word.
* I’ve spent years passing complaints up to people who never hear them. Here the person who hears one can act on it.

Let my partner hear the complaint instead. In the first dream I still decide. In the second my partner decides. We can change both people’s assignments and keep the second dream. We can keep every visible detail of the original scene and miss the difference between the dreams.

The comparison concerns what the dreamer would keep in the picture under a particular change. Someone could have both wishes and feel the conflict for the first time when asked. The question itself can contribute to forming the dream.

## A question can come into existence

Keep a record of the questions that figure in a telling and the combinations of answers the teller entertains together. Here every role has one occupant, either me or my partner. In a pair the listener comes first, the buyer second. Use M for me and J for my partner Jo.

| Telling | Questions present | Variations entertained |
| --- | --- | --- |
| At the counter | Who listens? | M, J |
| We could arrange it either way | Who listens? Who buys? | MM, MJ, JM, JJ |
| Give the listener the choice | Who listens? Who buys? | MM, JJ |
| I have the last word | Who listens? Who buys? | MM, JM |

Try shortening the record in either of two ways.

1. Supply all missing answers. The first row turns into the second. We have credited the dreamer with considering an arrangement that had yet to occur to them.
2. Record the answers to each question separately. The second and third rows agree on each role. The dream has acquired a definite form while leaving either of us free to occupy either role.

Silence in a transcript alone warrants neither the first row nor the second. We stipulated which variations occurred to the speaker. Someone else’s list of consistent completions cannot supply that evidence.

## Did anything change in the earlier picture?

Cover the second letter of each pair. All three later rows give back M and J. Even the strongest possible agreement of this kind leaves room for invention. In the third row each old scene has **exactly one** extension. The same is true in the fourth. The two ways to extend the scene disagree about what happens when my partner listens.

In general let Q be the questions present and R a nonempty set of joint answers to Q. When a larger telling keeps the meanings of those questions fixed, restrict each of its answers to Q. Call it an *extension* if the resulting set is exactly R. Restriction in two steps gives the same result as covering all the extra columns at once.

Suppose one new question has answer set A. Extensions correspond exactly to choices of a nonempty subset of A for each old scene. Collect the new answers paired with that scene to go one way. Attach each of those answers to it to go back. In particular, extensions with unique answers correspond to functions R → A. The rule “I buy” is constant and “the listener buys” copies a role. Neither function is specified by R.

In the shop, for each listener we may allow me to buy, Jo to buy, or either of us to buy. That makes nine extensions, four of which settle the buyer for each listener. Which one gets imagined is extra information.

This gives two histories with the same beginning and end. Go straight from the counter to “the listener buys.” Or imagine all four arrangements first, then give up the two with divided responsibility. The first history consists of an extension. In the second, the last step revises a joint answer set on questions already present. A later “that’s what I wanted all along” could also report a rule recognized late. Dating a sentence cannot decide among these histories.

## A topology that gets the change wrong

Take the records as points for this experiment and fix a stock of questions and their answer sets for the comparison. Order the records by extension, including equality. The basic neighborhood of a telling consists of itself and all its extensions. These neighborhoods form a basis since an extension of an extension is an extension. This choice lets us ask for exact agreement on any earlier view, however much else has since been imagined.

Try this topology on the shop.

* **With both questions present throughout, the set of pairs cannot change continuously.** Group the tellings by their exact view on those two questions. Each group is open, since further extensions preserve that view. Its complement in this subspace is the union of the other groups and is open too. A continuous map from a connected space into this subspace must stay in one group. Thus even the passage from four pairs to two cannot be continuous here.
* **Allow a telling before the question of buying arose.** Take just the counter and the two rules in the last two rows. Any open set in this little space containing the counter contains both rules. No separation is possible. Indeed any family of extensions together with their common earlier telling is connected, however far the extensions diverge.

## What if I can only recognize a variation when I see it?

Keep both questions in view. This time a basic test names a finite list of pairs and asks if the teller entertains **at least** those pairs. Take unions of the sets passing such tests to get the opens. Two tests together just ask for the combined list.

Suppose the only available tellings are {MM} and {JJ}. The test for MM isolates the first and the test for JJ isolates the second. Now add {MM, JJ}. Every open containing either old telling contains the new one, so the three together are connected.

**The stock of scenes has stayed exactly the same.** What has become imaginable is that these two scenes could be variations of a single dream. We supplied that recognition in adding the third record. The topology lets us work out its consequences. It gives no criterion for when the dreamer will make the connection.

For any finite stock of pairs we can compute exactly which tellings are connected in a given repertoire. Join two records when one answer set includes the other. The components of this undirected graph are the connected components for the tests above. Indeed, an open containing the smaller record contains the larger, so no separation can cut an edge. Conversely, testing for every pair in a given record picks out all its supersets in the repertoire. Each component is a union of these open sets. Its complement is too.

This gives a reason to resist filling out the repertoire in advance. If it contains every nonempty set of pairs, the union of any two records connects them. We would have assumed the very power of imagination we wanted to investigate. Even with a smaller repertoire, a chain of such comparisons says nothing about whether someone actually made the passage gradually. [The question about a work growing on someone](https://github.com/isomorphisms/de-finetti/issues/2) asks just what that would take.

## Back at the counter

Suppose that after thinking about the bin I remember the man at the counter differently. I had been listening for the size of the hinge. Now I’m listening for how many people on his street have the same doors. Cover the buyer column and we still recover exactly who listened. We have preserved the answer to our question while losing what changed about listening.

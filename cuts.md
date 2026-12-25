# What belongs to the cut?

[The reader and the joke](shading.md) · [Sources and other continua](continua.md)

Just before a sentence gives the narrator away, I am annoyed. Just after
it, I am laughing. Three accounts leave everything strictly before and
strictly after unchanged.

- I was still annoyed at that very sentence.
- I already found that sentence funny.
- For that sentence alone I was bewildered.

If I may cut the history there, which stretch of the reading has to
include my bewilderment? We can calculate exactly what that decision costs.

## A test that needs no instants

Fix one history. Allow it to be divided into finite lists of successive
pieces. One division can refine another. Each finer piece belongs to
one parent, the parent maps preserve order and compose, and any two
divisions admit a common refinement. Include the undivided history.
These are assumptions about the **allowed inspections of the same history**.
They can fail if making one observation prevents making another.

Choose a comparison, for instance whether the reader could distinguish
the way they were waiting for the news at different stages. Specify on
whole pieces where that comparison detects a contrast. Require that
if it detects a contrast in a piece it detects one in every parent.
Equivalently, a piece that passes the comparison has only passing subpieces.
One could judge stretches directly. If states at occasions are available,
one possible rule is that every pair visited in the stretch must be
indistinguishable for this comparison.

> For every admitted comparison there is a finite division of this
> history in which each piece passes that comparison.

The division can depend on the comparison. Common refinement handles
any finitely many together. One division working for every future comparison
would be stronger. To assert an actual change we also need a contrast
somewhere. Constant enjoyment passes trivially.

Suppose early and middle are indistinguishable, middle and late are
indistinguishable, and early and late can be told apart. For that comparison
an early → middle → late history passes if we can cut at the shared middle.
With only early and late present, pieces sharing ends cannot pass all the
way across. Each passing piece must carry one label and neighboring pieces
must carry the same one. Let the pieces meet without sharing anything and
a single cut can hide the switch. Even the shared-end test allows a
staircase of abrupt changes too small for the chosen comparison.

### Finding a contrast that survives every division

Fix a comparison for which **every** division leaves a piece with a
contrast. Could the failure move around so much that there is no
consistent place to keep looking?

Call a piece persistent if every refinement of its division leaves
at least one descendant in that piece with a contrast. Include the
identity refinement. Work in ordinary classical logic.

1. Every division has a persistent piece. Otherwise each of its finitely
   many pieces could be cleared of contrasts by some refinement. A common
   refinement would clear all of them.
2. A persistent child has a persistent parent. If a refinement cleared
   the parent, combine it with the child's division. This would clear
   the child. Conversely, in any chosen finer division a persistent
   parent has a persistent child, by the same finite argument as in step 1.
3. Thus the parent maps on persistent pieces are order-preserving
   surjections. They send the **first** persistent piece to the first
   persistent piece. These choices agree across *all* divisions.

This says more than choosing the first contrast in a current division.
That contrast might disappear at the next inspection. Persistence
quantifies over all refinements and need not be decidable from observations
made so far.

Without the ordering, a set-indexed directed inverse system of finite
nonempty sets of pieces with contrasts still has a coherent choice by
[the finite inverse limit lemma](https://stacks.math.columbia.edu/tag/086J).
The ordered proof gives a distinguished choice without that appeal to
compactness. Neither proof supplies a physical instant.

For example, take two consecutive ordered blocks with outer endpoints.
The first has no last occasion, the second no first occasion. Let the
reader have one experience throughout the first block and another
throughout the second. Divide at any finitely many named occasions, with
shared ends. Exactly one piece straddles the gap. These pieces agree
under refinement. No occasion belongs to all of them, since a cut closer
to the gap on its own side will exclude it. We can locate the change in
the divisions even when it has no date in the order.

## When subdivision recovers familiar kinds of continuity

Now add much stronger hypotheses for comparison. Take a nondegenerate
compact connected linear order T with the order topology, first and last
occasions, and a history f ∶ T → X into a Hausdorff space. Allow every
finite list of cuts including both ends. T has no adjacent occasions.
Here we **have** assumed a continuum of occasions. We have imposed no
order or arithmetic on X and no clock for how long the reading took.

Use every open cover of X, including infinite covers, as a comparison.
A piece passes if its **entire image lies in one member** of that cover.
Different pieces may use different members. A and B below denote
consecutive cuts in the list.

| Pieces required to pass | Exact condition on the history |
| --- | --- |
| [A, B] with both endpoints shared at interior cuts | Continuous |
| [A, B) and the last occasion separately | Right-continuous with left limits |
| (A, B] and the first occasion separately | Left-continuous with right limits |
| (A, B) and each cut separately | Both one-sided limits exist wherever applicable |

Each test asks for a successful finite division for every cover. The last
row describes a **regulated** history in the sense used here. A side
limit is a point of X such that every neighborhood of it contains all
values on a sufficiently short stretch strictly on that side. “Sufficiently
short” just means we can choose a nearer cutoff in the order. No sequences
or metric are assumed.

For the discrete vocabulary *annoyed, amused, bewildered*, assume constant
annoyance to the left and constant amusement to the right. The shared-end
test rejects all three opening stories. Attaching the cut to the stretch
that begins there permits only amusement at the cut. Attaching it to the
stretch that ends there permits only annoyance. Giving the cut its own
record permits all three. This last convention has consequences too.
If annoyance and amusement both recur arbitrarily close from the left,
no last open piece approaching the cut can pass the singleton cover.

### How much continuum have we put in?

Even omitting a clock, the benchmark assumption on T is strong. In
classical mathematics the ordinary unit interval is already available as
an order quotient. Here is how to see it.

Start with the two ends of T. At each finite stage insert a new occasion
strictly between every adjacent pair so far selected. The resulting
countable order D has a selected occasion **between any two of its members**,
though it need not be dense in T. Its order completion is the usual closed
real interval up to order isomorphism. Indeed D without its ends and the
rationals strictly between
zero and one can be matched by alternately inserting the next unmatched
element on either side in the corresponding gap. Density makes each
finite extension possible. Match the ends too and then pass to cuts.

Send each occasion t of T to the supremum, in this completion, of the
selected occasions at or before t. This nondecreasing map is onto. For a
cut not already represented in D take in T the supremum of its lower
class, which exists by compactness. Every selected occasion in the upper
class is strictly above this supremum, since a cut missing from D has
no least upper-class member. Thus the supremum has the required cut.
The map is continuous since the preimage of a strict upper ray is the
union of the strict upper rays based at occasions mapping above its
threshold. Surjectivity and density of the completed order give that
equality. Likewise for lower rays.

That quotient can collapse whole stretches and depends on our choices.
It is no privileged scale of time, let alone of taste. The earlier proof
about persistent pieces had no such assumption on the episode.

### Why the tests force those conditions

**Side limits.** All four tests imply the open-piece test. Suppose there
is no left limit at t, an occasion other than the first. Consider all
opens of X that contain no entire image f((s,t)) for any s < t.
These cover X, because every candidate for a left limit has a neighborhood
in which the values fail to stay. In any finite division some open piece
contains a whole left tail at t, whether t is a cut or lies between cuts.
It cannot pass. The same argument works on the right.

**Agreement at the cut.** For any open neighborhood U of f(t), use the
cover by U and X ∖ {f(t)}. Only U contains f(t). A passing piece that
includes t has to map into U. With closed pieces their union around t
contains a neighborhood of t. With [A, B) pieces we get a right
neighborhood unless t is last. With (A, B] we get a left neighborhood
unless t is first. This proves the required continuity assertions.

### Why those conditions suffice

Fix a cover. Around each t choose a closed order interval containing t
in its interior relative to T. Choose its ends close enough that the
part strictly to the left of t fits in a member of the cover and the
part strictly to the right fits in a member. Use the corresponding
limits, omitting the side that does not exist at an endpoint. We can
take the outer ends inside the required stretches since there are no
adjacent occasions.

For the right-continuous case choose the member on the right to include
f(t) and the whole right stretch. Reverse this for the left-continuous
case. For continuity choose a single member containing the image of the
entire interval.

By compactness finitely many of these interiors cover T. Cut at both
outer ends of T and at **every selected interval's endpoints and its
chosen t**. Take an occasion strictly between consecutive cuts A and B.
One selected interval contains it in its interior. That interval spans
[A, B] because neither endpoint of the interval lies between the cuts.
Its chosen t cannot lie strictly between them either.

Hence (A, B) lies on one side with its image in one member. For [A, B)
the left endpoint A is on the same side or is the chosen t at the
beginning of a right stretch. In either case it belongs with the piece.
The reverse argument covers (A, B]. For [A, B] use the entire selected
interval. This proves all four implications.

The closed-piece proof needs only closed singletons in X, the T₁ axiom.
It even works if **each pair** in a piece need only share some cover
member, possibly different for different pairs. For the reverse implication
compare each occasion in the piece with t using the special cover above.
For a single arbitrary cover, pairwise containment can be weaker. Take
three labels and cover them by the three pairs. The side-limit argument
above uses containment of the whole stretch and arbitrary covers.

Compare [Dana Fraňková, Theorem 2.3, p. 438](https://dml.cz/bitstream/handle/10338.dmlcz/147937/MathBohem_144-2019-4_7.pdf#page=3)
for the oscillation criterion on a real interval with Banach-space values.
The order and open-cover arguments here give the stated comparison without
a norm. [De Marco](https://www.numdam.org/item/RSMUP_1990__84__195_0.pdf)
takes a different route, distinguishing the left limit, point value and
right limit in the domain itself.

## Which part could observation settle?

Even a schedule meeting every nonempty open interval can miss one occasion.
Suppose two regulated histories into a Hausdorff space agree at every
such sampled occasion. They have the same left limits. Otherwise take
disjoint neighborhoods of the two proposed limits and go sufficiently
far along both left tails. A sampled occasion there would have to put
the common value in disjoint sets. Likewise for right limits.

Consequently dense **direct** observations under these assumptions can
settle that there was a jump, in the sense of unequal side limits.
They need not settle what the reader experienced at the cut. All three
opening histories agree off that one occasion. Right continuity determines
every value except possibly the last. Record the final value too and the
whole right-continuous history is determined.

More generally, a nonempty set of occasions is hit by **every** dense
schedule exactly if it contains a nonempty open subset. If its interior
is empty its complement is itself dense. An intermediate experience can
be required to last across an open stretch, or allowed at a single instant.
That choice changes what absence from the record can rule out.

### Exactly one occasion may remain open

There is an order-only version of the sampling question. Assume a densely
ordered episode. For this argument alone suppose the only possible phases
are early, middle and late, in that order, with no returns. The reader can
skip the middle. Sample every open interval in the sense that each nonempty
open interval contains at least one sampled occasion. We see both early
and late, and never middle.

Every occasion at or before an early sample must be early. Every occasion
at or after a late sample must be late. The occasions left undecided form
a convex set containing no sample. It cannot contain two distinct occasions,
since the open interval between them would contain a sample.

If none is left, there is only the direct transition. If one occasion
is left, assigning it **any of the three phases** gives exactly the same
sampled history. All three assignments respect the order. To conclude
that the reader skipped the middle, we need something like the extra
premise that the middle, when present, persists on an open stretch.
This argument orders phases of a single history, without ranking pleasures.

### A positive report as the only open test

Suppose only *said it* has its own positive test. The two answers *silent*
and *said it* have opens ∅, {said it}, and the whole. Every open cover
contains the whole since it has to cover silence. All four tests now
accept every history.

But let “has said it by now” start at an interior occasion and include
that occasion. Its inverse image has a first occasion and is not open,
so the history fails continuity. “The utterance is strictly in the past”
starts strictly after the cut and does have an open inverse image. The
same utterance supplies both examples. What changes is which question we
asked of it.

A repair for arbitrary targets is to specify an occasion t and a positive
test U holding there. Require a division with **every closed piece touching
t** mapped into U. This is exactly ordinary continuity when required for
every such t and U. Those pieces contain a neighborhood of t. Conversely
one can put neighboring cuts inside the open inverse image, using the
outer end itself if t is an endpoint. Now the comparison names a place
and a test, information the unmarked cover discarded.

At the opposite extreme, make every answer in a finite list separately
open. A continuous history on a connected episode has to be constant.
An attained label and its complement would otherwise pull back to a
separation. Continuity of the reader's pleasure, continuity of a verbal
classification, and the continuity of some observation rule therefore
need separate arguments.

An increasing relabeling that transports the order, cuts and record
preserves all four tests. Reversing the order exchanges the two half-open
rows. No rule yet distinguishes a faster change from a slower one.

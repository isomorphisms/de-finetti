# Which details have to be seen together?

[The face I couldn't have drawn](impression.md) · [Candidate toposes](README.md)

Suppose I can see the eyes and mouth together in one crop of a photograph, and the eyes and jaw in another. Between them I see everything. Could I dispense with the view of the mouth and jaw together?

Take a view to be any subset of those three regions. In this invented example, every part of a fitting view fits. The blank fits by convention.

| Fits | Conflicts | Unasked |
| --- | --- | --- |
| Each region alone, eyes with jaw | Eyes with mouth, the whole face | Mouth with jaw |

I already know the whole conflicts. But if I cover the eyes in both crops, I'm left with the mouth alone and the jaw alone. Both fit. I still don't know whether the mouth fits **with** the jaw. If I want a way of dividing up the photograph that continues to work when I hide something, the original two crops may fail me.

## What can the missing answers change?

A **completion** fills in the unanswered comparisons while respecting the rule. It describes one way the answers could cohere. We needn't assume the observer had answers waiting. A completion exists exactly when no recorded conflict is contained in a recorded fit. Necessity follows by hiding details. For sufficiency, mark every view containing a recorded conflict as conflicting and let everything else fit. At the other extreme, let only the recorded fits and their subsets fit. Every completion must accept at least these and reject at least the views containing a recorded conflict. The two extremes therefore agree precisely on the forced answers.

From here on assume the record admits a completion. Call a conflict **minimal** if all its proper parts fit. A view can be a minimal conflict in some completion exactly when

- no recorded fit contains it, and
- it contains no recorded conflict as a proper part.

To see this, add the view to the recorded conflicts. The first condition guarantees consistency. Reject just the views containing one of these conflicts. By the second condition all proper parts of the new conflict fit. Conversely, violating either condition precludes minimality as a conflict.

In the example, the eyes with mouth are already a minimal conflict. The mouth with jaw might be another. The whole face cannot be minimal because it contains the eyes with mouth.

## A rule for taking the photograph apart

Divide a view into pieces, allowing overlaps and requiring their union to be the view. Call the division **sufficient** if the following works for every completion. Choose any part of the view to keep visible. If what remains visible in each piece fits, the whole visible part fits.

**A division is sufficient exactly when each possible minimal conflict within the view lies entirely in at least one piece.**

Suppose some visible part conflicts. It contains a minimal conflict since there are only finitely many parts. If a piece contains that minimal conflict, the visible portion of that piece must conflict too.

Conversely, take a possible minimal conflict missed by all the pieces. Choose a completion in which it is minimal and keep just that part visible. Every piece now shows a proper subset, so every piece fits and the visible whole conflicts.

For the table above, use eyes with mouth and mouth with jaw. We can leave out eyes with jaw because that pair is known to fit. If we learn that mouth with jaw fits too, we can use eyes with mouth and the jaw alone. A single additional judgment changes which comparisons we can safely omit.

## What would ordinary covers assume?

Suppose for a moment we knew every verdict. Allow any family of pieces whose union is the view. In particular we can divide each view into individual details. If fit on the pieces always implied fit on the view, then **a view would fit exactly when all its details fit separately**.

Take the set of details that fit separately. That's a single [agreement set](impression.md) representing the whole table. Conversely, one agreement set makes every such division sufficient. So choosing ordinary covers and requiring fit to glue would settle the question of the single portrait before we had looked at a single face.

## The topology determined by the comparisons

Order the views by inclusion with arrows from smaller to larger. For each completion assign a singleton to a fitting view and the empty set to a conflicting view. Hiding details preserves fit, so the restriction maps exist and are unique. This gives a presheaf. Since there is at most one section, the sheaf condition for a cover asks exactly that fit on every piece imply fit on the covered view.

A cover must still work on restriction to any smaller view. This explains the demand to try every choice of what stays visible. The test above gives the **finest Grothendieck topology** in which all these presheaves are sheaves, subject to the union requirement.

- A view covers itself.
- Intersecting the pieces with a smaller view keeps each possible minimal conflict in that smaller view intact in some piece.
- If we subdivide each piece sufficiently, each possible minimal conflict lies in a piece and hence in one of its subdivisions.

Adding all subviews of the pieces gives the covering sieves. Any other topology satisfying the requirements must pass the same restriction test and so can admit only these covers. See [The Stacks Project, Lemma 7.47.11](https://stacks.math.columbia.edu/tag/00Z9) for the general construction. Here the requirement that the pieces span the view is an additional restriction on covers.

We can read the result backwards. **A view of at least two details can be a minimal conflict exactly when it has no sufficient cover by proper parts.** If it can, one piece would have to contain it all. Otherwise its proper parts together cover it and include every possible minimal conflict inside it. The union requirement makes singletons indivisible regardless of their verdict.

In the original encounter we have just the mismatch on the whole and our convention about the blank. Choose any nonempty part and let precisely the views containing it conflict. That part is now the sole minimal conflict. We could even choose the whole. I could have been wrong about the face although **every proper part would have looked right**.

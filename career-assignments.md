# How much of a career must a record remember?

[Career continuations](career-continuations.md) · [Issue #5](https://github.com/isomorphisms/de-finetti/issues/5) · [Check a word offline](career-calculator.html)

## 1. Does order matter?

A supervisor reads “one **a**, one **b**.” That settles which openings the worker qualifies for. Does it also settle the chance that the worker will be leading immediately after the two assignments?

Each assignment adds one credit of its own kind. The credit rule here depends only on how many of each kind the worker has. Suppose we can prescribe either order. Here is the entire stipulated law of responsibility. Each pair gives the probabilities of **(assisting, leading)**. The two pairs in each assignment column form the rows of its matrix, A or B.

| Starting role | After a · A | After b · B |
| --- | --- | --- |
| Assisting | (¾, ¼) | (¾, ¼) |
| Leading | (¼, ¾) | (¾, ¼) |

Read from left to right. A row distribution (1 − p, p) times A has leading coordinate (1 − p)¼ + p·¾ = ¼ + p/2. Multiplication by B gives ¼ for every p. The table below gives both products. Each describes the **endpoint** from either starting role. It does not specify the joint law of all intermediate roles.

| Order | Credits added | Either row of product |
| --- | --- | --- |
| ab | (1, 1) | AB gives (¾, ¼) |
| ba | (1, 1) | BA gives (⅝, ⅜) |

Either order gives positive probability to both roles. The difference is ⅛ in the leading coordinate. Even a complete list of roles within reach would miss it.

**Exact answer.** With m credits of type a and at least one b, the file needs to distinguish exactly m + 1 cases to recover the full product. Count the a’s since the last b. With no b, the credits specify the word.

The fractions are assumptions for a calculation. No worker data enter. In §7 even the credits and both rows together fail to settle who can get a referral. [When a job restricts the order of shifts](career-rotations.md), the same calculation gives a test for whether a finite extra record can ever suffice.

## 2. The last b divides the word

Let m and n count the a’s and b’s in a word w. Let k be the length of its final run of a’s. Write M(w) for the product. Two starting values, p = 0 and p = 1, give its two rows once we restore the other coordinate as 1 − p<sub>out</sub>.

### No b occurs

The only word is a<sup>m</sup>. Each a halves the signed distance of p from ½. Thus

> p<sub>out</sub> = ½ + (p − ½)2<sup>−m</sup>.

The two entries in the leading column are ½ − 2<sup>−m−1</sup> and ½ + 2<sup>−m−1</sup>. At m = 0 the empty word ε gives the identity. Every finite m retains some dependence on the initial role.

### At least one b occurs

Write w = u b a<sup>k</sup> at its last b. Whatever u did, b sets p to ¼. After k halvings the gap below ½ is 2<sup>−k</sup>/4. Both rows have leading entry

> q<sub>k</sub> = ½ − 2<sup>−k−2</sup>,  q<sub>k+1</sub> − q<sub>k</sub> = 2<sup>−k−3</sup> > 0.

For example, all four words below have the same credit record (3, 1). Each row gives the result from either initial role.

| Word | k | Assisting | Leading |
| --- | --- | --- | --- |
| aaab | 0 | 3/4 | 1/4 |
| aaba | 1 | 5/8 | 3/8 |
| abaa | 2 | 9/16 | 7/16 |
| baaa | 3 | 17/32 | 15/32 |

**Necessity at fixed counts.** For each k from 0 to m, the word a<sup>m−k</sup>b<sup>n</sup>a<sup>k</sup> realizes it. Strict increase separates all m + 1 products, even at one fixed initial p. Every sufficient extra record must determine k given the counts. The formula proves the converse.

**No fixed window suffices.** For any length ℓ, ba<sup>ℓ+1</sup> and aba<sup>ℓ</sup> agree in counts and in their last ℓ letters. Their products differ. Even an arbitrary fixed finite set of extra labels fails as m grows. For fixed m and positive n the minimum fixed width is exactly ⌈log₂(m + 1)⌉ bits.

## 3. Who supplies the assignments?

Prescribing ba and discovering ba in a file can give different answers under the very same transition table.

Give everyone b. Then give a to each leader and b to each assistant. Reading **ba** now discloses that the worker was leading after b. Conditional on seeing ba, the chance of leading at the end is ¾. Prescribe ba to everybody and it is ⅜.

| How the second step is set | Overall leading chance | Value |
| --- | --- | --- |
| Use the role after b | ¼·¾ + ¾·¼ | 3/8 |
| Draw a independently with chance ¼, otherwise b | ¼·⅜ + ¾·¼ | 9/32 |

Both rules produce **ba** a quarter of the time and **bb** the rest. The word frequencies alone leave the difference unresolved.

### The assumption behind multiplication

Give each situation x its finite set S<sub>x</sub> of local states. An allowed step e from x to y carries a nonnegative matrix M<sub>e</sub> with rows in S<sub>x</sub>, columns in S<sub>y</sub> and row sums one. Here x = (m,n). The two steps go to (m + 1,n) and (m,n + 1). Every local set contains the two roles and the matrices are A and B throughout.

**Controlled Markov assumption.** Given the entire past and the step now supplied, the conditional law of the next local state is the row for the present state and that step. Reusing a letter’s table across dates and situations also assumes that this law is unchanged there. Neither assumption says who will actually be offered a or b.

For e from x to y followed by f from y to z, condition on the intermediate state j in S<sub>y</sub>. Summing over its alternatives gives

> M<sub>ef</sub>(i,t) = ∑<sub>j ∈ Sᵧ</sub> M<sub>e</sub>(i,j) M<sub>f</sub>(j,t).

Induction gives μ M<sub>e₁</sub> ⋯ M<sub>eᵣ</sub> from an initial row μ. Match the actual intermediate spaces, even when unrelated spaces have equal sizes. A forbidden path has no product here. Powers P<sup>r</sup> cover repetition of one fixed kernel. Adaptive offers require a rule for choosing steps given the past, and access requires its own account.

## 4. When can the word be discarded?

A record may stand for an operation. Adding credits, for instance, translates every starting credit balance by the same pair. To attach one matrix to that operation, every spelling of it must give the same matrix.

Let Σ* consist of all words in the step labels, including ε. Write ρ for a multiplication-preserving map onto the monoid S of represented effects. Give each letter a fixed stochastic matrix on the same state set. Extend by M(uv) = M(u)M(v) and M(ε) = I. For a semigroup use nonempty words and omit the identity requirement.

**Descent criterion.** There is a unique homomorphism F on S with M = F ∘ ρ exactly when, for every pair of words u and v,

> ρ(u) = ρ(v) ⇒ M(u) = M(v).

**Proof.** If F exists, equal inputs give equal products. Conversely set F(s) = M(w) using any representative of s. The implication makes this independent of the choice. Representatives u and v of s and t give the representative uv of st, so F(st) = F(s)F(t). Every s has a representative, forcing uniqueness.

**Presentations.** If the stated relations present S, it suffices to check each relation. Replacing u by v inside xuy preserves the product by multiplication on the two sides. Symmetry and finite chains give every equality generated by the relations. A list of true but incomplete relations need not suffice. With different spaces, use the path category. Compare parallel paths and replace them only in composable contexts. The proof is unchanged [1, 2].

### The credit square

Equal count pairs are related by swaps ab ↔ ba, since adjacent swaps sort every word into a<sup>m</sup>b<sup>n</sup>. Descent to credits is therefore equivalent to AB = BA. Section 1 disproves it for the given matrices.

**Which replacements for B work?** Any two-role kernel acts on p by an affine map g. If g commutes with A, it takes A’s unique fixed point ½ to itself. Conversely every such g has form ½ + t(p − ½), which commutes with halving. For example, rows (⅞, ⅛) and (⅛, ⅞) work. Either order with A gives rows (11/16, 5/16) and (5/16, 11/16).

## 5. The smallest record for both questions

For responsibilities alone the possibilities for the matrix are P<sub>i</sub> = A<sup>i</sup> and R<sub>j</sub> = BA<sup>j</sup>, with i, j ≥ 0. The P maps have distinct positive slopes 2<sup>−i</sup>. The R maps are distinct constants q<sub>j</sub>. Their multiplication is

> P<sub>i</sub>P<sub>j</sub> = P<sub>i+j</sub>,  R<sub>i</sub>P<sub>j</sub> = R<sub>i+j</sub>,  X R<sub>j</sub> = R<sub>j</sub> for every X.

Thus **ab = b and bb = b** present the matrix monoid. They delete every letter before the last b. The remaining words a<sup>i</sup> or ba<sup>j</sup> are distinguished by the slopes and constants, so no equality is missing.

### Keep the credits as well

Take the image of w ↦ (credits(w), M(w)) in the product of the two monoids. Only jointly attainable pairs belong. Two words agree here precisely when they agree in both coordinates. Any sufficient record determines this pair, giving a unique map from attainable records onto the image. If the records compose under concatenation, this map preserves multiplication.

By §2 the image is exactly the triples (m,n,k) with 0 ≤ k ≤ m and k = m when n = 0. On concatenating u then v, add the two credit counts componentwise. The new run length is

> k(uv) = k(v) if v contains b, otherwise k(u) + m(v).

This law follows by locating the last b. It is associative because it computes the triple of the concatenated word. The identity is (0,0,0).

| At length d | Number of records | At d = 10 |
| --- | --- | --- |
| Complete word | 2<sup>d</sup> | 1,024 |
| Credits alone | d + 1 | 11 |
| Matrix alone | d + 1 | 11 |
| Credits and matrix | 1 + d(d + 1)/2 | 56 |

For matrices there is P<sub>d</sub> and one R<sub>k</sub> for each k < d. For pairs, add 1 for a<sup>d</sup> to the sum of m + 1 for m = 0,…,d − 1. Even though the two separate totals agree at every depth, the partitions differ from depth two onward. Compare ab with bb for the same product, or ab with ba for the same credits. Prefix any of these pairs by more a’s.

## 6. Which pasts have the same future?

Fix the rules, the deadline, who acts at each step and the goal. Let H contain the admitted histories, including every prefix, and G ⊆ H those at which the goal holds. As in the [career-continuations note](career-continuations.md), keep two sets after h.

> D(h) = {v ∣ hv ∈ H},  L(h) = {v ∣ hv ∈ G}.

They answer “may this suffix occur?” and “would it end at the goal?” The empty suffix tests the present. An admitted history with no way to succeed has ε in D and L empty. Every inadmissible history has both sets empty because H is prefix-closed. These histories form one absorbing failure state if any exist.

### Histories are tested on the right

Identify h and h′ just when their pairs agree. For each u,

> D(hu) = {v ∣ uv ∈ D(h)},  L(hu) = {v ∣ uv ∈ L(h)}.

Removing an initial u in this way is a **left quotient**. Hence equality survives appending u, a **right congruence**. The pairs themselves can serve as states. Any proposed merger of different pairs fails on a suffix in their difference. This proves minimality, the Myhill–Nerode construction applied to the two outputs together [3]. For a finite alphabet, finitely many states suffice exactly when both languages are regular. Each output then has a finite machine and their product computes both. The converse follows by reading either output.

### Operations are tested on both sides

Write [h] for a state and let T<sub>u</sub> send [h] to [hu]. Write O(w) for the two membership answers for H and G. With actions in reading order, T<sub>uv</sub> = T<sub>u</sub>T<sub>v</sub>. Then

> T<sub>u</sub> = T<sub>v</sub> ⇔ O(xuy) = O(xvy) for every x and y.

Indeed x ranges over representatives of all reachable states and y tests equality of the resulting states. This is the **syntactic monoid** for the paired output [4]. A state compares histories from one origin. An operation must agree from every reachable state. In general the proposed multiplication [u] · [v] = [uv] would depend on the representative v. Section 8 gives a witness.

## 7. A referral the role matrix misses

Suppose every assignment string is permitted. An opening specifies a minimum count for each credit. For every pair of nonnegative integer thresholds supply a separate application event, allowed only when both are met. Each application ends the history successfully for the goal “application filed.”

At assignment histories the pairs (D,L) now distinguish **exactly the counts**. Equal counts stay equal after any further assignments. Unequal counts can be separated by testing the larger value on a differing coordinate and zero on the other. On assignment words the operations T likewise agree exactly at equal counts. A terminal state rejects further letters. In particular T<sub>ab</sub> = T<sub>ba</sub> while AB ≠ BA.

### Now change access to one job

Keep the credit rules. For a particular vacancy both workers meet the written requirements. A separate referral is needed to get hired. Stipulate that a supervisor can supply it only to someone whose first assignment was a, and that the employer may then hire. Let r mean referral and j mean hire. Add precisely the suffixes r and rj after assignment strings starting with a. Take this hire as the goal.

| History | Credits | Matrix | Is rj successful? |
| --- | --- | --- | --- |
| abb | (1, 2) | B | Yes |
| bab | (1, 2) | B | No |

Each word ends in b. Both have the same endpoint matrix for either starting role, yet the suffix rj separates their futures. No further assignment changes the first letter. Neither a positive entry nor the worker’s qualification supplies the supervisor’s assent.

### The joint history state

On admitted histories, keep the reachable values of **([h], credits(h), M(h))** when all three queries are required. Give non-assignment events fixed updates, for instance zero credits and identity matrices here. Collapse invalid histories to failure if no numerical output is required there. Each coordinate updates from the previous state and the next letter. A suffix, a count or a matrix entry witnesses each difference. This proves the coarsest exact grouping. If counts alone determine all future answers, [h] is redundant. The referral rule prevents that simplification.

## 8. Does a state determine an operation?

Apply §4 with ρ(w) = T<sub>w</sub> from §6. Assume a fixed matrix per letter on a common space for all words under test. There are two different requirements.

| What is given? | When does it determine M(w)? |
| --- | --- |
| The operation T<sub>w</sub> | T<sub>u</sub> = T<sub>v</sub> implies M(u) = M(v). |
| The reached state [w] | [u] = [v] implies M(u) = M(v). |

For total word maps, the second test is stronger. T<sub>u</sub> = T<sub>v</sub> gives equality at the initial state [ε] in particular. If products are defined only along admitted paths, restrict comparisons to those paths with matching types. Do not assign a stochastic law to failure by default.

### The original table separates these tests

Start in the assisting role. Use the leading probability as the output of a history, in place of the two membership answers. Two histories now have the same future outputs exactly when their present probabilities agree. The empty suffix tests this value and each next letter updates it deterministically.

From p = 0, either a or b gives ¼. No following word can tell which occurred. Yet preceding them with b gives ba and bb, with values ⅜ and ¼. Thus [a] = [b] while T<sub>a</sub> ≠ T<sub>b</sub>. The proposed product [b] · [a] would change if [a] were written [b].

**The full matrix is recoverable from the operation.** Prefixes b and ba feed ¼ and ⅜ into a proposed word. Two operations that agree on all reachable states agree on those two inputs. Affine maps agreeing at two distinct points coincide everywhere, including at 0 and 1. These are the two rows. Conversely equal matrices act alike on every distribution.

This also explains why two local roles can coexist with unbounded exact memory in §2. Observing the role and supplying the next step suffices to sample one transition. Reconstructing a distribution from a file with no recorded outcomes requires distinguishing arbitrarily many different probabilities.

## 9. When a grouped table invents a path

Now keep the event order and group *states*. A different test applies. In the [transfer example](https://github.com/walnut-burgundy/strang/issues/7), hire sends E only to U₀. The same job title covers U₀ and U₁. Only U₁ can transfer to V. A year inside lets either U state reach either one.

> E → U₀,  U₁ → V.  Grouped by title, E → U → V.

The detailed hire row into U is (1,0). The transfer column out is (0,1)ᵀ. Their Boolean product is 0, while the two grouped entries give 1 ∧ 1 = 1. With a year between, the all-ones middle block makes the detailed product 1. A closing date before that year turns an invented shortcut into an invented job opportunity.

### Exact aggregation for prescribed events

Let Q(i,C) equal 1 if detailed state i is in block C and 0 otherwise. For each event e, let P<sub>e</sub> be the detailed matrix. The condition for an exact block matrix B<sub>e</sub> from every starting state is

> P<sub>e</sub> Q = Q B<sub>e</sub> for every e.

Over the Booleans the left side lists reachable blocks. The right side repeats one row per source block. Hence members must reach exactly the same blocks under each event. For stochastic matrices the left side instead sums probabilities into each target block. Equality of these sums is strong lumpability [5]. The common rows define B<sub>e</sub>. Substitution gives P<sub>u</sub>Q = QB<sub>u</sub> for every word. One step from each state proves necessity.

For deterministic histories with the failure state included, this Boolean condition says precisely that appending a letter respects the grouping. Requiring the two answers for the empty suffix to agree within each block then preserves all suffix answers by induction. Section 6 finds the coarsest such grouping.

Exit probabilities ¼ and ¾ to V with the rest staying in U pass the Boolean test and fail the stochastic one. Even a single gateway row in a large off-diagonal block may send its entire mass out. Sparsity by itself gives no small exit bound.

### The original credit grouping passes

From (c,i), step e goes to (c + δ<sub>e</sub>,j) with probability M<sub>e</sub>(i,j), where δ<sub>e</sub> is its credit increment. Summing over j gives 1 in that credit block from either role. The grouped updates commute, even though the detailed products differ. The qualification marginal is exact.

## 10. Did anyone get the first year?

In the [two-college construction](career-continuations.md), a paid placement supplies the year of experience the target employer counts. Follow each person across the row.

| College | Internship? | Award | Year 1 | Year 2 |
| --- | --- | --- | --- | --- |
| A | Yes | Degree | Placement | Target job |
| A | No | Degree | Other work | Other work |
| B | Yes | Degree | Other work | Other work |
| B | No | Degree | Placement | Target job |

Every adjacent pair count agrees across colleges. Multiplying the pooled conditional frequencies along the route from no internship gives 1 · ½ · 1 = ½ at both. The linked fraction who got the job among those without an internship is 0/1 at A and 1/1 at B. Even perfect adjacent counts cannot identify that fraction. The missing datum is which graduate entered the placement.

**Read as a complete rule book** through year two, the rows and their prefixes give a stronger conclusion. At A after “no internship, degree,” other work is admissible and L is empty. At B, “placement, target job” belongs to L. A suffix may include another person saying yes. To establish that an applicant can force a result one also needs to specify refusals, delays and who controls each event.

**Read as observations,** the rows establish who did get the job. Observing no hires cannot by itself exclude a route. To investigate the role model, link assignments in order to roles before and after, record offers and selection, then compare transitions within the same role and step across different earlier histories. A systematic difference would challenge the assumed sufficiency of those states.

**“It could happen to me.”** Hold the file, the rules and every matrix fixed. In one account the worker has no idea. In another the worker experiences the prospect affirmatively. All calculations agree in the two accounts. The [primitive C(P)](README.md) requires its own report or assumption. Equating it with non-exclusion, L being nonempty or a positive matrix entry would add a premise.

## 11. Which swaps are harmless?

A later b erases the responsibility difference between ab and ba. It adds one b credit to both records, so the counts still agree. Can finitely many word equations present the joint record of §5?

**On the letters a and b, no finite set of word equations suffices.** A complete family, indexed by r = 0, 1, 2, …, is

> a b a<sup>r</sup> b = b a<sup>r+1</sup> b.

For r = 0 this identifies abb with bab, exactly the pair a referral distinguished in §7. For r = 1 it identifies abab with baab. Both sides always have the same counts and end in b.

### Completeness

Keep the last b and the trailing a’s fixed. Inside the part before that b, find an adjacent ba. There is another b to its right. Up to and including the next b, the substring has the form b a<sup>r+1</sup> b for some r ≥ 0. Applying the displayed equation from right to left swaps the chosen ba to ab.

Each swap removes one inversion, a pair of positions with b before a. Sorting terminates. All words with n > 0 reach the same representative a<sup>m−k</sup>b<sup>n</sup>a<sup>k</sup> for their triple. With n = 0 there is only a<sup>m</sup>. This proves the equations generate exactly the joint equality.

### Why one cannot stop at any finite list

Omit the equation at r. Start with b a<sup>r+1</sup> b. Any applicable side must use both b’s. A left side needs an a before the first b, which is absent. A right side has to match the whole word and so needs exactly the omitted index. No first rewrite is possible. Yet the missing equation is true.

Even a different finite presentation on these letters would fail. Each of its equations, being true, has a finite derivation from the complete family. Finitely many such derivations use only finitely many indices. Their union would imply every equation, contradicting the omission argument.

**Changing generators cannot help.** Suppose a finite presentation on X exists. Choose spellings σ of a,b in X and τ of every x in X over a,b. Translate the finite relations by τ and add a = τσ(a), b = τσ(b). Extend both substitutions to words by concatenation. For any true u = v, translate a derivation of σ(u) = σ(v) back by τ. The two added equations join u and v to those translations. This would give a finite presentation on a,b.

## 12. Checking the calculation

The [calculator](career-calculator.html) runs locally. Save the HTML file and open it in a browser. Move the last b without changing the credits, compare the two rows, or run the exhaustive check. The arithmetic is visible in the file.

Check both columns using only integers. Start with the identity. For each letter multiply on the right by the appropriate integer matrix below and multiply a common denominator by 4.

| Letter | Top row | Bottom row |
| --- | --- | --- |
| a | (3, 1) | (1, 3) |
| b | (3, 1) | (3, 1) |

After d letters the denominator is 4<sup>d</sup>. Compare all four entries with §2 by cross-multiplication. Through length 12 there are 8,191 words including ε. At length 12 alone there are 4,096 words, 13 credit pairs, 13 matrices and 79 joint records. Direct multiplication agrees with §2 on all 8,191 words. The triple update agrees with direct counting on all 98,305 ways to split them, including empty pieces. The proofs cover all lengths.

### Mathematical sources

**[1]** Tobias Fritz, [Comparison of statistical experiments beyond the discrete case](https://tobiasfritz.science/2020/statistical_experiments.pdf#page=11) (2020), slide 11. Finite stochastic maps and the Chapman–Kolmogorov sum for composition.

**[2]** Tero Harju, [Lecture Notes on Semigroups](https://users.utu.fi/harju/semigroups/Semigroups.pdf#page=26) (2017), §3.2, pp. 26–29. Generated congruences, replacement in context and the free commutative monoid.

**[3]** Jan Rutten, [The Method of Coalgebra](https://www.cs.cornell.edu/courses/cs4810/2025sp/Handouts/Rutten.pdf#page=103) (2019), §8.6, Theorem 183 and Exercise 184. Minimal automata from residual languages.

**[4]** Jiří Adámek, Stefan Milius and Henning Urbat, [A Categorical Approach to Syntactic Monoids](https://lmcs.episciences.org/4505/pdf#page=26) (2018), Theorems 4.5 and 4.7. The reachable minimal automaton and its transition monoid. Section 6 uses the set case with a pair of outputs.

**[5]** John G. Kemeny and J. Laurie Snell, [Finite Markov Chains](https://math.pku.edu.cn/teachers/yaoy/Fall2011/Kemeny-Snell_Chapter6.3-4.pdf#page=2), §6.3, Theorem 6.3.2. The common block totals test. Section 9 applies it to each prescribed event separately.

### Problem and related questions

[The stipulated table](https://github.com/isomorphisms/de-finetti/issues/5) · [Recognition across professions](https://github.com/isomorphisms/de-finetti/issues/4) · [Words and operations](https://github.com/walnut-burgundy/computer-science/issues/90) · [Block sparsity](https://github.com/walnut-burgundy/strang/issues/7) · [Growth of career histories](https://github.com/walnut-burgundy/alphabet-of-mathematics/issues/1) · [The Wild Prologue](https://isomorphismes.wordpress.com/2011/08/09/semigroups/)

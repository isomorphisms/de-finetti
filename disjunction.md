# What would a disjunction law commit us to?

[The daily quota](quota.md) · [Candidate toposes](README.md)

“I can see how someone in this class might make a fortune.”

Suppose I go down the roll asking, for each student, “Can you see how this one might?” Must I get at least one yes?

If the class is finite, I can get that conclusion from a rule about **two** claims. Split the class in half and keep a half for which I get a yes. Keep splitting until I reach a name. This takes for granted that the original claim meant the disjunction over this roll, and that the answers stay fixed while I ask.

Here is the proposed rule, with C(∅) false throughout.

> C(P ∪ Q) holds exactly when C(P) or C(Q) holds.

The rule allows both answers to be yes. It also implies monotonicity. If P ⊆ Q then P ∪ Q = Q, so a yes to P gives a yes to Q.

Reaching a name gives us someone about whom the speaker can say “could be.” It leaves open who will make a fortune, if anyone. Even that one name needn’t be mine. The very same name can come up whether the school arranges the lucrative job or the graduate’s father does.

There is a small test of how much the binary rule assumes. Stop the [daily records](quota.md) after two days. We have four records, sixteen subsets and 65,536 ways to answer all sixteen questions. **Only sixteen** obey the rule with C(∅) false. The four singleton answers determine the rest by repeated unions, and each choice works by giving a yes to any set containing at least one affirmed singleton.

## How far can we split?

Allow the records to run indefinitely again. Take a fixed yes or no answer C(P) for every subset P of W. For a family of claims, the proposed law gives a yes to their union exactly when at least one member gets a yes. How large a family do we allow?

* If the rule holds for **arbitrary** unions, apply it to the union of all the singletons in P. Then C(P) holds precisely when P meets L = {w ∈ W ∣ C({w})}. Conversely, testing whether P meets a fixed L obeys the rule for arbitrary unions. This is exactly the assumption about witnesses in the quota example.
* Even the rule for **countable** unions leaves room for a yes without any such witness. Give P a yes exactly when P is uncountable. A countable union of countable sets is countable, and any union containing an uncountable set is uncountable. Every finite beginning gets a yes, since the remaining letters give an arbitrary binary sequence. No singleton does.

Here and below we use classical set theory with choice. The second example tests what follows logically from the countable rule. It makes no claim about how anyone recognizes a possibility.

## An extra law about finishing the record

When I split a class I eventually reach a name. When I split records according to the next letter, I can keep a yes at every step without ever reaching a singleton. Try granting just this passage to the limit.

> If every finite beginning of a record gets a yes, its singleton gets a yes.

Together with the countable disjunction rule this **forces one answer to every question** once we know the answers on cylinders. Form D by keeping the records whose finite beginnings all get a yes. The binary rule ensures the table passes the [one-day extension test](quota.md#what-the-answers-determine). Then

> C(P) holds exactly when P ∩ D ≠ ∅.

If P meets D, the extra law gives a yes to a singleton inside P. By monotonicity P gets a yes too. If P misses D, each of its records has some rejected beginning. There are only countably many finite strings. The rejected cylinders therefore have a union with answer no, and this union contains P. Again use monotonicity.

Conversely, testing against a closed set of witnesses obeys both laws. Thus in this space the two laws characterize exactly the rules given by closed sets of witnesses. The only countable union we needed was the union of all cylinders answered no. We can enumerate the finite beginnings even though we can’t enumerate the complete records.

### Would the rule for two claims have sufficed?

Let r be the unbroken run of R’s. For each whole number n ≥ 0 let wₙ reach the weight for the first n days and fall short every day after that. Give P a yes if it contains r **or** contains infinitely many of the wₙ.

This obeys the binary rule. If neither set contains r and each contains only finitely many wₙ, their union has the same properties. Any beginning containing an F fits at most one wₙ and excludes r. Thus the only beginnings that get a yes are strings of R’s, and {r} gets a yes, so the extra law holds too.

Yet the set of all the wₙ gets a yes while every one of its singletons gets a no. It misses D = {r}. In fact “She could fall short eventually” gets a yes while **every proposed day for the first shortfall** gets a no.

## Could we replace a yes by positive probability?

For a nonempty set L of witnesses, ask for a single countably additive probability on all subsets of W such that

> μ(P) > 0 exactly when P meets L.

This is possible **exactly when L is at most countable**. Each witness must have positive mass by testing its singleton. At most n points can have mass at least 1/n, and every positive mass reaches one of these thresholds. Conversely, give a finite nonempty L equal masses, or enumerate a countably infinite L and assign masses 1/2, 1/4, 1/8, … in order. Put no mass elsewhere.

Now restrict the questions to finitely many days. **Every table passing the one-day extension test with a yes at the empty beginning passes this probability test.** From each yes cylinder, build one record as before, appending R whenever that keeps a yes. There are only countably many cylinders. Give the distinct records masses as above. Every yes cylinder gets positive mass and every no cylinder gets zero. Any question about finitely many days is a finite union of cylinders, so the binary rule gives the same answer as positive probability there too.

In the quota example the records with finitely many R’s are countable, since each is specified by a finite list of days. All records together are uncountable by diagonalization. The two accounts agree on every finite question. Only the first admits the proposed probability representation on all claims.

So even the complete table of finite answers cannot tell us whether we could mean “positive probability” throughout. To get further we had to say how an affirmation behaves when we divide a claim into alternatives and when we pass from the successive beginnings to a whole record. Which of those operations does the experience of *could* allow?

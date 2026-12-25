# What does a second price tell us?

[Candidate toposes](README.md) · [Interactive price triangle](price-triangle.html) (open the saved HTML file in a browser)

A share trades at 100. Its call trades at 3. Later the share is still at 100 and the call trades at 4. Someone explains that the implied volatility rose. We ask how they found out. They point to the very two option trades we wanted them to explain.

The calculation can be impeccable. Where did the explanation come from?

## What was numbersix asking for?

[Nonius asked](https://www.eye51.com/np_archive/viewtopic.php?p=28291#p28291) what it meant for the two prices to be of the same nature. Told to keep reading, [he reported back](https://www.eye51.com/np_archive/viewtopic.php?p=28293#p28293). He had, and the text was still incomprehensible.

On [October 13, 2014](https://www.eye51.com/np_archive/viewtopic.php?p=28302#p28302), numbersix said his own mathematical attempt had failed. He wanted to start with both traded prices. Introducing another hidden cause such as a fluctuating risk premium still left him asking [why people bought and sold the option](https://www.eye51.com/np_archive/viewtopic.php?p=28306#p28306). [deeds raised the converse objection](https://www.eye51.com/np_archive/viewtopic.php?p=28308#p28308). A trader can use a risk premium to summarize what happens without believing it governs the world.

The attribution rests on public statements. In the Nuclear Phynance discussion of *The Blank Swan*, numbersix [calls it his book](https://www.eye51.com/np_archive/viewtopic.php?p=28092#p28092) and [introduces a film about his thesis](https://www.eye51.com/np_archive/viewtopic.php?p=28250#p28250) crediting Elie Ayache. [ITO33 identifies Ayache](https://ito33.com/management/elie/) as cofounder, former volatility trader and author. There is an earlier clue in [Ayache, Forsyth and Vetzal (2003), p. 1](https://cs.uwaterloo.ca/~paforsyt/convert.pdf#page=1). The ITO33 address printed for E. Ayache uses *NumberSix*. This strongly supports the attribution. We can still distinguish claims made under the handle from those in the signed texts.

In [*The Blank Swan*, chapter 1, pp. 4–5](https://catalogimages.wiley.com/images/db/pdf/9780470725221.excerpt.pdf#page=4), Ayache invokes Borges’s Pierre Menard. Copying Cervantes would give Menard the desired words. Why then is writing them an undertaking? In Ayache’s comparison, even after a model replicates the option, someone trades it and puts in play a parameter the replication took as fixed. The payoff instructions can remain identical throughout.

## One settlement suffices for a Dutch book

Suppose I commit to buying two tickets together. One costs 80 cents and pays a dollar if P. The other costs 30 cents and pays a dollar if P is false. Same settlement date, zero interest, both enforceable, exactly one pays. In the one history I live through, I lose a dime. I needed no frequency and no averaging to see this in advance.

Now I can buy the second for 20. Does the pair return a dollar for a dollar? Check whether the writer of the first can cancel it after seeing the result. If so, P may hold and I may receive nothing. The algebra of P and its denial remains intact. The description of what I bought was wrong.

[De Finetti, *Foresight*, p. 102 and note (a)](https://www.stat.unm.edu/~ronald/courses/Int_Bayes/definetti_exchangeability.pdf#page=9) explicitly treats an event as singular. His elicitation asks a person to name a rate at which either side of a sufficiently small bet is acceptable. He even asks what happens if the person choosing sides knows more. Coherence restricts the rates I can jointly offer. Each pair of rates (80, 20) and (40, 60) in cents passes the same test. Coherence alone cannot select 80 cents or establish an 80% physical chance of success. A bid from a customer reveals still less about the price at which they would sell.

[On August 13, 2010](https://www.eye51.com/np_archive/viewtopic.php?p=28118#p28118), numbersix objected to reading him as another de Finetti. Why presume that the possibilities to which we might assign rates can already be delimited? [Three days later](https://www.eye51.com/np_archive/viewtopic.php?p=28127#p28127) he explicitly endorsed using risk-neutral probabilities to interpolate prices. The question is what licenses the list on which the calculation is made.

## Give ourselves the list

Here is a deliberately small reconstruction. One period, zero interest, no dividends, simultaneous frictionless prices, borrowing and short selling allowed. All three terminal share values are admissible. Each column gives a payoff.

| Share at expiry | Cash | Share | Call struck at 100 |
| ---: | ---: | ---: | ---: |
| 90 | 1 | 90 | 0 |
| 100 | 1 | 100 | 0 |
| 110 | 1 | 110 | 10 |

The share and cash alone give equal increments down the rows. The call has increments 0 and 10. No position in the first two columns replicates it.

Write S and V for the two prices now. The following portfolios each pay 10 in exactly one row and zero in the others.

| Row | Position | Cost |
| ---: | --- | ---: |
| 90 | Hold 100 cash and one call, short one share | 100 − S + V |
| 100 | Hold one share, borrow 90 and sell two calls | S − 90 − 2V |
| 110 | Hold one call | V |

All three costs must be strictly positive. A free or cheaper portfolio in the table would give an arbitrage. Conversely, every payoff is a linear combination of these three portfolios. A nonnegative payoff that is positive somewhere has nonnegative coefficients with at least one positive, so it has positive cost.

The costs sum to 10. Divide by 10 to get weights on the three rows. Their weighted average of the three points (90, 0), (100, 0), (110, 10) is (S, V). The allowed pairs fill the **open triangle**. [Move the two prices](price-triangle.html) to see which portfolio becomes free at each edge. Compare [Kohn’s trinomial model, pp. 4–5](https://math.nyu.edu/~kohn/derivative.securities/2007/section2.pdf#page=4).

At S = 100 the triangle cuts out the interval 0 < V < 5. The weights are (q, 1 − 2q, q), where q = V/10. A call price of 3 gives (0.3, 0.4, 0.3). A price of 4 gives (0.4, 0.2, 0.4). Every row remains possible. The second price supplies information even though it rules out no terminal share value. Recovering q and announcing that V changed because q changed repeats the opening maneuver.

## Does recalibration rule out a fixed law?

[In *The End of Probability*, pp. 41–43](https://par10.ito33.com/articles/1011_ayache_0.pdf#page=2), Ayache links fixed states to replication. That implication needs a completeness hypothesis. He makes precisely this distinction in [his 2008 article, pp. 39–40](https://www.ito33.com/articles/0807_nail.pdf#page=6), and [numbersix reserves the word *derivative*](https://www.eye51.com/np_archive/viewtopic.php?p=28127#p28127) for replicable claims. The example above tests the broader mathematical assertion.

Ayache also argues that trading novel contracts can break the very list of possibilities. How far could we get with the weaker observation that traders keep recalibrating? Add a day before expiry when we learn which row of this **single** joint table applies. Entries are pricing weights in twentieths.

| News tomorrow | 90 | 100 | 110 | Row total |
| --- | ---: | ---: | ---: | ---: |
| A | 1 | 8 | 1 | 10 |
| B | 4 | 2 | 4 | 10 |

Today’s prices are (100, 2.50). After A they are (100, 1), after B (100, 4). The updated conditional weights change while the joint rule stays fixed. Nothing here identifies real-world frequencies. Even if we stipulate this very law for the actual draws, repricing still occurs. Repricing alone cannot decide the issue.

The qualification matters. If tomorrow’s call could only cost 1 or 4 and today it cost 4, selling today and buying back tomorrow would never lose and would gain after A. This proposed tree can fail. Inventing a different tree after every observation would give up that test.

## Was the distinction available yesterday?

Forget the news label in the table. In both A and B the share can end at 100. Every predicate of the final share price agrees on those two histories, yet the answer to “Is tomorrow’s call price 4?” differs. No predicate of the terminal price alone can give that answer. Equivalently the event B is not the inverse image of any set of terminal prices.

That proves a limitation of the **specified** language. It leaves open whether anybody had drawn up the richer table before trading began. For that we could look for a dated description of the signal and an advance rule for using it. The table we just invented could never settle that historical question.

[Morava’s reconstruction of Lévi-Strauss, §§5–6](https://arxiv.org/pdf/math/0306174#page=4), offers a useful standard. A map reversing multiplication in the eight-element quaternion group witnesses a consistent reading of a formula. Identifying its elements in a particular myth takes additional work. Likewise the triangle supplies two prices on an equal footing today. It supplies neither a theory of why someone traded nor a proof that all future distinctions could have been named in advance.

## Forgetting the weights

In [his 2020 commentary on *The Category of Probabilistic Mappings*](https://lawverearchives.com/wp-content/uploads/2025/07/1962.probmap.pdf#page=2), Lawvere describes passage to relations. For finite stochastic tables mark the positive entries. A sum of products of nonnegative entries is positive exactly when some intermediate point gives two positive factors. Thus the support of a composite is the composite relation.

Can we recover weights from bare nonempty finite supports, compatibly with relabeling and merging cases? On {gain, loss}, symmetry forces halves. On {gain, default, other loss}, it forces thirds. Merge the last two entries. Gain now has weight one third, contradicting the original half. So there is no assignment respecting both demands. A person can still supply additional judgments, or a price can impose another equation.

Even support assumes too much for one purpose and says too little for another. It presumes we can list the cases. And in [the five-case example](README.md), the first two rows both admit P and its denial. Give P and its denial equal weight in both rows if you like. The affirmative experience C(P) holds throughout only the first. **What could be named, what could be settled, what someone experiences as possible and what they will pay are four different questions.**

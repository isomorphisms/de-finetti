# Would I still let you settle the account?

[Back to the candidate toposes](README.md)

Last summer I let the camp office work out what I owed. This summer I keep the time sheets and work it out myself. Here is an invented example of what could have changed.

The camp bills by the minute. Two families trade identical blocks of time. On my statement the office adds a charge for one block and credits me for the other. Each block is worth exactly 800½ cents before rounding. Either nearest cent is allowed at a tie.

| What the office does | Exact value | Entered on my statement | Who gets the half cent? |
| --- | --- | --- | --- |
| Charges me | 800½¢ | 801¢ | The office |
| Credits me | 800½¢ | 800¢ | The office |

I owe a cent for exchanging like for like. Each entry passes inspection. The office can truthfully say it rounds charges and credits to the nearest cent.

Suppose the owner does this on purpose wherever the rules leave room. The owner can do it all summer without offering an excuse or making a clever argument. I might agree to a one-cent fee for the exchange. I trusted the owner to settle the account and she quietly took every liberty in her own favor. The office gets a cent. I get to spend the evening checking the rest of the bill.

I still need the camp. I trust the owner to add two numbers correctly. I no longer trust the owner to decide what to do with the extra half cent.

## Who gets the benefit of each choice?

Look at each occasion on which the office had a genuine choice. Did it take the largest permitted charge and the smallest permitted credit every time? One tie resolved against the office refutes “every time” on that record. If there were no choices, the record tells us nothing about discretion.

The same question makes sense when the options have no prices. Whenever either of two families can be asked to cover an inconvenient pickup, does the organizer always spare their own family? We need to know which options were available and who preferred which one. We need no common unit for a cent and an afternoon.

## One rule for both entries

“Always take the favorable end” is one consistent rule. What I expected was a rule that would give the same value to the same block **whichever of us stood to gain**.

Let E be the set of entries. For each entry e, let q(e) retain the facts we agree should govern valuation. Here that is just the exact magnitude. The office records a whole number of cents r(e), also a magnitude. We keep the direction of payment separately.

Can we fill in a table f of values for the observed kinds of block so that r = f ∘ q?

- If we can, any two entries with the same q must agree in r.
- Conversely, if they agree, take the value from any entry in each row of q. This defines f on the observed rows and reproduces the statement.

Each entry taken alone fits such a rule. Together they give incompatible answers for the same row. Reverse the choices, charging 800¢ and crediting 801¢. The same test fails, though now every tie went in my favor.

**Can the office take every advantage and still pass this test?** Suppose the charges are for 800½¢ and 900½¢ and the credits for 700½¢ and 600½¢. The office charges 801¢ and 901¢ and credits 700¢ and 600¢. The office keeps two cents. Each row has only one entry, so a table fits the entire record. More unmatched entries need never refute this symmetry. One credit for the *same* 800½¢ block, entered as 800¢ after the office charged 801¢, would refute the proposed symmetry.

What belongs in q depends on what we owe each other. Put the direction of payment back into q and the original two entries pass immediately. Agree in advance to round ties to the even cent and I could check a single charge. The ledger alone cannot establish the owner's purpose.

The same calculation helps locate a leak in a prohibition. Suppose the aim is to exclude goods made with forced labor, wherever produced. Give an importer two shipments identical on every field used for admission, one made with forced labor and one without. No decision based on those fields can admit just the second. A domestic ban can coexist with this failure. Even if the buyer sees a lower price, the price alone cannot say how the saving was obtained.

## Who decides what counts as one entry?

I get the owner to agree in writing that each half cent will go to the even cent, on charges and credits alike. I go back to letting the office settle the account.

I book two afternoons at 801½¢ apiece. I cancel both in time for a full refund. The office may list the afternoons separately or together on either document.

| Document | What the office lists | What changes hands |
| --- | --- | --- |
| Bill | Two lines at 801½¢ | I pay 802¢ twice, or 1604¢ |
| Refund | One line at 1603¢ | I get back 1603¢ |

The office keeps a cent again. Every entry obeys the agreed rule. Even if I try each entry in the opposite direction, the value comes out the same. The computer can do all the arithmetic correctly. The owner need only decide which items go on the same line.

The wording “full refund” supplies a test we can run before arguing about anyone's motives. **Can they give back less than I paid simply by changing the grouping?** Suppose the owner tries both ways and takes whichever leaves her the cent. She has kept her word about ties and carried on the very practice that cost her my trust. The same totals could come from two different forms that leave a clerk no choice. I still want my cent back.

### Could we write a better tie rule?

Write f(x) for the whole number of cents posted for a line worth exactly x cents. We want exact whole cents left alone. We also want a bill for two equal items to agree with a bill for their sum.

> 2 f(801½) = f(1603) = 1603

The left side is even. **No rule for rounding each line in isolation can do both.** The contradiction tells us something about what we must remember between entries.

Keep the family's exact cumulative charges less credits, carrying the fractions across invoices. Use this figure even after a bill is paid. Post the change in its rounded value each time.

> rounded balance after − rounded balance before.

With the same even-cent convention the exact balances are 0, 801½, 1603, 0. I see +802, +801 and −1603 on my statement. The second 801½¢ block adds only 801¢ because I have already paid the first half cent in excess.

Every intermediate rounded balance occurs once with each sign. The net amount therefore depends only on the two endpoints. A return to the starting balance costs nothing.

There is a price to rounding the total. With ties to even, increasing that total from ½¢ to 1½¢ posts 2¢ for an item worth exactly 1¢. To preserve whole-cent increments as well, we could send every tie in the running total toward the larger integer. Adding any whole number of cents then shifts the rounded total by exactly that amount.

### How much did the promise determine?

Suppose the current bookings determine which changes are allowed and what each change costs. Include all the terms that affect these prices in the booking record. Require that we can get back to the empty booking from any reachable one and that every such round trip costs zero in total.

Take two ways of reaching the same booking. Append the same cancellation to each. Since both sums are zero, the two ways must have cost the same. We can therefore assign each booking a value, the cost of reaching it from empty. An entry must cost the value after the change minus the value before it. The refund promise forces this difference form while leaving the actual values open.

With prices fixed for each booking, I can let the office group entries as it pleases. The owner's choice can no longer cost me that cent. I would still check the time sheet if she charged me for a late pickup.

## Why did I pay?

Compare two ways the camp director could sign the enrollment email.

> Camp Director, doctoral candidate

or

> Camp Director, Ph.D. (cand.)

The director is a candidate and has yet to earn a doctorate. Suppose the director deliberately puts the degree first and abbreviates the qualification so parents will credit the director with having earned it. I think that attempt is dishonest even when I read every letter and see through it. A record containing only academic status gives the same answer for both signatures. It discards the very choice I object to.

I tell my children to think of $7.99 as eight dollars. A storekeeper may have put the seven there to get it into my head or simply copied a convention. I can object in either case.

School is out. I have to be at work before the other programs open. This camp is my only way to cover the shift. In one case I take the signature to mean the director has a doctorate. In another I see what the director is doing and distrust the director for it. **I pay in both cases because I need to keep my job.** In the [partition model](README.md), the row “paid” is mixed for the proposition “I took the director to have a doctorate.” Even a complete record of summer payments can leave it mixed if both histories admit the same payments.

My employer gets one word from me, “available.” If the room people have for me is about the size of “Bob, the bicycle guy” or “Chris, the statistics guy,” I can pick the one word I give them. The director chose a way of writing to get credit for work still to be done. I choose what to disclose to keep my private life out of a decision about my job. Counting how much each of us omitted would miss why we did it.

Could I refuse the camp's price and keep my job? Suppose the other programs are affordable and the employer now offers a shift they cover. I could say “available” again. The employer has given me an option without learning anything more about my children.

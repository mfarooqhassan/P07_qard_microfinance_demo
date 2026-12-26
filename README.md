# Qard Hasan and Group Murabaha Microfinance on ERPNext

**Showcase.** A working loan book for an Islamic microfinance institution, built on ERPNext (Frappe v16). The
institution lends in two ways: an interest-free Qard Hasan, and a Group Murabaha in which it buys goods for a member and
sells them at cost plus an agreed profit, paid monthly. The system makes each loan's schedule, checks the written rules,
keeps count of the days late, posts every entry to the ledger and, at each month-end, places every loan in a stage and
books the allowance for loans that may not be repaid. Every entry is a real, balanced debit and credit in the ERPNext
ledger.

The client is fictional: **Rahmat Islamic Microfinance Limited**, with 120 borrowers in 24 groups and 150 loans. Every
name and amount is demonstration data, in PKR.

## What the client gets

| Part | What it gives the client |
|---|---|
| Loan document | One form for either product: borrower, amount, term, disbursement date; the instalment schedule is made when the loan is saved |
| Written rules | Every loan is checked against the rules for its product. A loan that breaks a rule is refused, and the screen names the rule |
| Automatic posting | One button posts the entries of a loan; pressing it again posts only what is new |
| Stages | Each loan is in stage 1 (on schedule), stage 2 (more than 30 days late) or stage 3 (more than 90 days late), worked out from the days past due |
| Month-end run | Stages every loan and books the allowance for expected credit losses in one entry |
| Board report | A printable report for the board from each month-end run |
| Home page | Banner, count cards, charts and eight daily buttons, one click to each screen |
| Client guide | A plain PDF that teaches each button, step by step, for ordinary employees |

## The rules the system enforces

| Product | Rule |
|---|---|
| Qard Hasan | No profit and no excess over the amount lent |
| Qard Hasan | No late charge. Every payment equals the instalment due |
| Qard Hasan | Only a fixed processing fee that covers the documented cost, paid separately in cash and never taken out of the amount lent |
| Qard Hasan | No sale or guarantee arrangement attached to the loan |
| Qard Hasan | Funded from the institution's own equity and donations |
| Group Murabaha | The institution must first buy the goods: a supplier invoice is required |
| Group Murabaha | The profit is a flat rate fixed when the loan is signed, and the instalments add up to the amount financed |
| Group Murabaha | The group members guarantee each other, and no fee is charged for it or for anything else |
| Group Murabaha | A late charge follows the written formula, and every late charge goes to the charity fund and never to income |

## The journal entries

| Moment | Debit | Credit |
|---|---|---|
| Qard Hasan: the loan is paid out | Qard Hasan receivable | Cash |
| Qard Hasan: the processing fee | Cash | Recovery of Qard processing cost |
| Qard Hasan: each instalment | Cash | Qard Hasan receivable |
| Murabaha: the goods are bought | Goods held for Murabaha sale | Cash |
| Murabaha: the sale to the member | Murabaha receivable | Goods held for Murabaha sale (cost), Deferred Murabaha profit (profit) |
| Murabaha: each instalment | Cash | Murabaha receivable |
| Murabaha: the profit earned in that instalment | Deferred Murabaha profit | Murabaha profit earned |
| Month-end | Expected credit loss expense | Allowance for expected credit losses |

An entry that does not balance cannot be created.

**Worked example, loan GM-0048 (Group Murabaha).** Goods bought for 70,000 from a supplier, with the invoice recorded.
Profit at the flat 22% a year over 18 months is 23,100, so the price is 93,100. The sale entry is
Dr Murabaha receivable 93,100, Cr Goods held 70,000 and Cr Deferred Murabaha profit 23,100. Instalment 1 brings in
5,171 in cash and releases 1,283 of the deferred profit to Murabaha profit earned.

**Worked example, loan QH-0040 (Qard Hasan).** 20,000 lent over 12 months: Dr Qard Hasan receivable 20,000, Cr Cash
20,000. The 500 processing fee is paid separately in cash. Instalment 1 of 1,666 is Dr Cash, Cr Qard Hasan receivable.
No profit and no late charge can ever be recorded on it.

## The month-end allowance

The allowance for each loan is its exposure, multiplied by the chance of default for its stage, by a forward-looking
weighting of three economic scenarios, and by the share lost if the loan defaults. A loan already in stage 3 has
defaulted, so it carries the full chance of default. The chance of default and loss rates are assumptions held in the
Settings, to be replaced with the client's own history.

Month-end run of 30 November 2026:

| Product | Stage | Loans | Principal still to collect (PKR) | Allowance (PKR) |
|---|---|---|---|---|
| Qard Hasan | 1 | 14 | 136,286 | 2,548.54 |
| Qard Hasan | 2 | 4 | 71,668 | 10,051.43 |
| Qard Hasan | 3 | 2 | 37,500 | 31,875.00 |
| Group Murabaha | 1 | 53 | 2,336,306 | 35,979.07 |
| Group Murabaha | 2 | 8 | 716,672 | 82,775.62 |
| Group Murabaha | 3 | 4 | 248,892 | 174,224.40 |
| **Total** | | **85** | **3,547,324** | **337,454.06** |

The allowance is 9.5% of the principal still to collect. The run posts one entry for the difference from the allowance
already in the books: Dr Expected credit loss expense 337,454.06, Cr Allowance for expected credit losses 337,454.06.

## Headline figures

| | |
|---|---|
| Borrowers and groups | 120 borrowers in 24 groups |
| Loans | 150 (85 active) |
| Instalment lines made by the system | 1,740 |
| Loans more than 30 days late | 18 |
| Journal entries in the ledger | 1,399, all submitted |

## Screens

**Home page: banner, count cards, charts and the eight daily buttons**

![Home page: banner, count cards, charts and the eight daily buttons](screenshots/01_home_page.png)

**The loan list: product, borrower, days past due, stage and principal still to collect**

![The loan list: product, borrower, days past due, stage and principal still to collect](screenshots/02_loan_list.png)

**One Group Murabaha loan: the instalments and where the loan stands**

![One Group Murabaha loan: the instalments and where the loan stands](screenshots/03_one_loan.png)

**The month-end run: loans staged and the allowance required**

![The month-end run: loans staged and the allowance required](screenshots/04_month_end_run.png)

**The board report printed from the month-end run**

![The board report printed from the month-end run](screenshots/05_board_report.png)

**The month-end journal entry: expected credit loss expense and the allowance**

![The month-end journal entry: expected credit loss expense and the allowance](screenshots/06_allowance_entry.png)

## In this repository

| File | What it is |
|---|---|
| `CLIENT_BRIEF.md` | What the client asked for |
| `DEMO_SCRIPT.md` | A ten-minute walk-through of the screens |
| `screenshots/` | The screens of the finished system |

## What is not published

The rules engine, the ERPNext app and the automated checks are not published here. The full source and the sealed
handover pack are delivered in a paid engagement.

## Limits

- The allowance is not discounted to present value. For terms of 6 to 18 months the effect is small, and it is a policy
  choice for the auditor to confirm.
- The 30 and 90 day stage limits, the late charge formula, the profit rate and the way the group guarantee works are
  policy choices. They need confirmation by the institution's Shariah supervisory board and auditor before real use.
- Collections follow-up, write-offs, early settlement, rescheduling and branch consolidation are not built.
- This is a portfolio build for a fictional client. It has not been audited, and nothing here is a Shariah ruling. The
  licensed text of the AAOIFI standards was not reproduced; the rules are described in my own words.

## Rights

All rights reserved. See `LICENSE`. Enquiries: through my LinkedIn profile, linked on my GitHub profile.

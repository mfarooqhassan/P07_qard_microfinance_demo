# Client brief: Rahmat Islamic Microfinance Limited (fictional)

## The client

Rahmat Islamic Microfinance is a small Shariah-compliant microfinance company in Karachi with three
branches (Korangi, Landhi, Malir). It lends to women and men who run very small businesses, in groups of
five who stand guarantor for each other. It offers two products:

- **Qard Hasan**: a small interest-free loan for an emergency, school fees, medical treatment or a
  household repair. The borrower repays only what was lent. The company may recover only its actual cost of
  processing, the same fixed amount for every loan.
- **Group Murabaha**: the company buys the goods the borrower needs for the trade (a sewing machine,
  shop stock, feed) from a supplier, then sells them to the borrower at cost plus an agreed profit,
  paid in monthly instalments.

Today the loan officers keep these records in spreadsheets and paper registers. Arrears are noticed late,
late payment money is mixed with income, and the auditor cannot see how the bad loans were staged.

## What the client asks for

1. A loan file for each Qard Hasan and each group Murabaha, with the groups, the borrowers and the
   instalment plan.
2. Recording of every repayment against its instalment, with days past due worked out each month end.
3. Staging of each loan by days past due (current, significantly weaker, non-performing) and the
   impairment allowance the company must hold for each stage.
4. The right accounting entries: Qard Hasan at disbursement and repayment, Murabaha (cost, deferred profit
   and its recognition over the term), late charges set aside for charity, and the impairment entries.
5. A monthly portfolio report for the board and the central bank: outstanding by product and branch,
   arrears, stages and allowance.

## What the client does not ask for

- Savings or deposit accounts, takaful (insurance) and mobile wallets.
- Weekly instalments: all instalments are monthly.
- Rescheduling of loans in difficulty; the client has no policy yet and will decide with its Shariah board.

## Points to confirm with the Shariah adviser and the auditor

- Whether the fixed processing fee on Qard Hasan is truly the company's actual cost and how it is proved.
- That late charges on Murabaha go only to charity and that nothing similar is ever taken on Qard Hasan.
- Whether group members may guarantee each other, and that no fee is taken for the guarantee.
- The days-past-due limits for the stages (30 and 90 days in the client's policy).
- Whether Qard Hasan may ever be funded from investment account money (the client says no).
- What happens to the profit on a Murabaha when a borrower pays early or cannot pay.

## Standards

AAOIFI Shariah Standard 19 (Loan, Qard) for the Qard Hasan rules, FAS 30 (Impairment, credit losses and
onerous commitments) for staging and allowance, FAS 1 (general presentation and disclosure) for the
statements, and, for the group Murabaha, FAS 28 and Shariah Standard 8, already used in Project 3.
The rules are written in the project's own words in Stage 2, with paragraph references; no text is copied
from the standards.

## Files received

- `data/input/groups.csv`: the 24 groups, their branch and field officer.
- `data/input/borrowers.csv`: 120 borrowers with group, trade and monthly income. No ID numbers, phone
  numbers or addresses are given.
- `data/input/loans.csv`: every loan since October 2024, both products.
- `data/input/schedule.csv`: each instalment with its due date, split between amount financed and profit,
  and what was paid and when.
- `data/input/client_settings.csv`: profit rate, fee, late charge rules and the stage limits.

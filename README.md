# Bank statement balance check

A simple way to check that a bank statement you converted from PDF to Excel or CSV is complete and correct, using the running balance the bank already prints on the statement.

## Why this works

Almost every bank statement shows the account balance after each transaction. That gives you a built-in answer key for every row:

```
previous balance + this transaction = balance printed on this row
```

If a row fails that rule, something went wrong on or just before that row: a missing transaction, a misread digit, or a debit that came through as a credit.

## Excel formula

Assume your converted statement has these columns, oldest transaction first:

| Column | Content |
|---|---|
| A | Date |
| B | Description |
| C | Amount (deposits positive, payments negative) |
| D | Balance as printed on the statement |

Put this in E3 and fill down:

```
=IF(ROUND(D2 + C3 - D3, 2) = 0, "OK", ROUND(D2 + C3 - D3, 2))
```

Every row that does not say `OK` shows the size of the gap.

If your file has separate Debit and Credit columns (C = debit, D = credit, E = balance), use:

```
=IF(ROUND(E2 - C3 + D3 - E3, 2) = 0, "OK", ROUND(E2 - C3 + D3 - E3, 2))
```

## Reading the gap

| What you see | Likely cause |
|---|---|
| Off by exactly twice the row's amount | Sign flipped: a payment was read as a deposit, or the reverse |
| Off by an amount that isn't in your list | A transaction is missing, often at a page break |
| Off by 9, 90, 900 (or 0.09, 0.90) | One digit was misread, common with scanned PDFs |
| Every row fails | Rows are newest-first: sort oldest-first and try again |

## Limits

- Some statements only print an opening and closing balance. Then you can check the total (opening + sum of amounts = closing) but not each row.
- Some banks print the balance only once per day. Compare against the last row of each day instead.

## A tool that does this for you

[ConvertStatement](https://convertstatementtoexcel.com/) converts PDF bank statements (digital or scanned) to Excel, CSV, Google Sheets, QBO, OFX, QIF or Tally XML and runs this check on every row automatically, flagging the rows that don't add up. 2 pages a day are free without signing up.

The method above works with any converter, or with a statement you typed in by hand.

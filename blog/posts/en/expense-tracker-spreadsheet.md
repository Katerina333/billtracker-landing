---
title: Expense Tracker Spreadsheet: How to Make One, With a Template
description: How to make an expense tracker spreadsheet in Excel or Google Sheets: a template to copy, SUMIFS formulas, a worked month and when a phone app is easier.
date: 2026-11-30
updated: 2026-12-22
key: expense-spreadsheet
cluster: expense-tracker-no-bank
keywords: expense tracker spreadsheet, how to make an expense spreadsheet, how to set up a spreadsheet to track spending, spreadsheet to keep track of expenses, how to track monthly expenses in excel, monthly expense tracker template, track expenses in google sheets, family budget spreadsheet, budget spreadsheet vs app
---

An expense tracker spreadsheet needs only two tabs: a log where every purchase gets one row (date, amount, category, who paid, note), and a summary that adds up each category with SUMIFS and compares it with your budget. That's enough to track monthly expenses in Excel, Google Sheets or Numbers. The spreadsheet itself is rarely the problem — getting the numbers into it every day is, and that's where a phone app can help.

Below is a layout you can build in ten minutes, the formulas it needs, a worked month, and an honest look at when a spreadsheet is the right tool and when it isn't.

## How to set up an expense tracker spreadsheet

Create a new file with two tabs and call them **Log** and **Summary**. Keep everything else out for now: no charts, no colour coding, no yearly view. You can add those once the habit is running.

The **Log** tab gets five columns:

| Column | What goes in it | Example |
|---|---|---|
| A — Date | the day you paid | Nov 3 |
| B — Amount | what you spent, as a plain number | 42.80 |
| C — Category | one word from your category list | Groceries |
| D — Who | the person who paid, if you share costs | Sam |
| E — Note | only if you'll need it later | school trip |

Two rules keep the log clean. First, type the amount as a number without a currency sign, so formulas can add it up. Second, make the Category column a drop-down list (Data → Data validation in both Excel and Google Sheets). Typos like "Grocerys" quietly break every total, and a drop-down makes them impossible.

## The summary tab: budget, spent and what's left

The **Summary** tab lists your categories in column A — 8 to 10 is plenty; our list of [envelope budgeting categories](/blog/envelope-budgeting-categories/) is a good starting point. Then add three columns:

- **B — Budget:** the amount you plan for that category this month.
- **C — Spent:** `=SUMIFS(Log!B:B, Log!C:C, A2)` — adds up every amount in the log whose category matches the name in A2. Copy it down the column.
- **D — Left:** `=B2-C2`.

If your month doesn't start on the 1st — say you're paid on the 25th — add a date condition: `=SUMIFS(Log!B:B, Log!C:C, A2, Log!A:A, ">="&$G$1, Log!A:A, "<="&$G$2)`, with the first and last day of your budget month in G1 and G2. To see who spent what, the same idea works with the Who column instead of the category.

That's the whole system. Everything else in fancy templates — progress bars, pie charts, monthly tabs — is decoration on top of these three columns.

## A worked month: what the summary looks like

Here is a household of two at the end of a month, with a planned budget of 2,800:

| Category | Budget | Spent | Left |
|---|---|---|---|
| Housing and bills | 1,400 | 1,400 | 0 |
| Groceries | 650 | 612 | 38 |
| Transport | 250 | 231 | 19 |
| Eating out | 180 | 205 | -25 |
| Subscriptions and phone | 70 | 70 | 0 |
| Health | 60 | 24 | 36 |
| Other | 190 | 148 | 42 |
| **Total** | **2,800** | **2,690** | **110** |

The summary answers the questions that matter in seconds. Eating out went 25 over, groceries came in 38 under, and 110 of the plan is still unspent. Next month you might move 20 from groceries to eating out — or decide the takeaways were the problem. Either way, the decision rests on real numbers.

## How to make an expense spreadsheet: a template to copy

If you'd rather not read the formulas line by line, here is the whole setup as a template. Open a blank file in Excel or Google Sheets and type exactly this:

| Where | What to type |
|---|---|
| Log, row 1 | Date · Amount · Category · Who · Note |
| Summary, row 1 | Category · Budget · Spent · Left |
| Summary, A2 to A9 | your categories, one per row |
| Summary, B2 to B9 | the monthly amount for each category |
| Summary, C2 | `=SUMIFS(Log!B:B, Log!C:C, A2)` |
| Summary, D2 | `=B2-C2` |
| Summary, row 10 | "Total" in A10, `=SUM(B2:B9)` in B10, then copy the formula to C10 and D10 |

Then six short steps turn it into a spreadsheet to keep track of expenses every day:

1. **Copy C2 and D2 down to row 9**, so every category gets its own sum. With more than eight categories, insert rows above row 10 first.
2. **Turn column C of the Log into a drop-down** that takes its options from Summary A2:A9. A new category then only needs adding in one place.
3. **Format Log column A as a date** and column B as a number with two decimals.
4. **Freeze row 1** on both tabs (View → Freeze Panes in Excel, View → Freeze in Google Sheets), so the headings stay visible as the log grows.
5. **Add conditional formatting that turns Left red below 0.** It's the only colour the tracker needs.
6. **Enter this month's fixed bills** — rent or mortgage, energy, internet, phone — so the log starts with real numbers.

The template works the same way in Google Sheets, and if you share the file, everyone in the household sees the same totals. The Google Sheets app lets you add rows on your phone too, although typing into small cells at the checkout is slow.

## Spreadsheet or app: which one fits you?

A spreadsheet is a fine expense tracker. The question is whether you will keep feeding it. Compare honestly:

| | Spreadsheet | Budget app on your phone |
|---|---|---|
| Logging at the till | awkward on a phone, so entries pile up | a few taps, done before you leave the shop |
| Cash spending | easy to forget until the evening | logged when you pay |
| Sharing with a partner | possible with a shared file, but edits can clash | everyone logs into the same budget |
| Custom analysis | anything you can build | the views the app offers |
| Setup | you build and maintain it | ready to use |

If you plan and review at a desk and only log a handful of bills, a spreadsheet works well. If most of your spending happens out and about — groceries, fuel, coffee, cash at a market — the gap between paying and typing is where tracking fails. Most people who abandon a spreadsheet don't give up on the formulas; they give up on catching up with three days of receipts.

{{app-cta}}

You don't have to choose one or the other. [Bill Tracker](/) handles the daily part: you type the amount on a large numpad, pick the envelope and save — no bank connection, no account to create, and it works offline. Each envelope can have its own monthly budget, so you see what's left as you go, and the month can start on payday. When you want the spreadsheet view, export every transaction in a space to CSV and open it in Excel or Google Sheets — you can build the same kind of SUMIFS summary on top of the export. If you share costs, a shared space lets two people log into the same budget on the free plan.

## Keeping a spreadsheet tracker going

If you stay with the spreadsheet, a few habits make the difference:

- **Log daily, not weekly.** Put a reminder at the same time every evening and enter the day's spending in one go. Three days of backlog is where most trackers die.
- **Keep the receipts in one place until they're entered.** A single envelope or a pocket in your wallet, emptied every evening.
- **Enter fixed bills on the first day of the budget month.** Rent, energy, internet and subscriptions don't change much, so log them once and your daily work is only the variable spending.
- **Check the gap.** Once a week, compare the total in your log with how much your account balance fell. A big gap means missing entries — usually cash.
- **Start a new tab or file each month.** Copy the Summary, clear the Log, and keep last month for comparison.

For the habit side of tracking — categories, cash, the weekly check — see our guide on [how to track monthly expenses](/blog/how-to-track-monthly-expenses/). If you'd rather skip the spreadsheet altogether, our page on a [budget app without bank connection](/budget-app-without-bank-connection/) explains how manual logging on the phone works.

## FAQ

### Is a spreadsheet good enough to track expenses?

Yes. Two tabs — a log and a summary with SUMIFS — give you every total you need. The weak point isn't the spreadsheet but the habit of entering each expense soon after paying, which is harder when the file lives on a computer.

### How do I track monthly expenses in Excel?

Make a Log tab with date, amount, category, who and note, one row per purchase. On a Summary tab, list your categories and use `=SUMIFS(Log!B:B, Log!C:C, A2)` to add up each one, then subtract it from your budget to see what's left.

### Does the same layout work in Google Sheets?

Yes. SUMIFS, drop-down lists and the date conditions work the same way in Google Sheets, and a shared sheet lets a partner add rows too. On a phone, though, typing into a spreadsheet is slower than into an app built for logging.

### Can I move from a budget app back to a spreadsheet?

With Bill Tracker you can export every transaction in a space as a CSV file at any time and open it in Excel, Google Sheets or Numbers. Many people log on the phone and review in a spreadsheet once a month.

### Should a family budget spreadsheet have one tab per person?

No — one log for the whole household works better, with a Who column. Separate tabs make the totals harder to add up and hide the shared picture. Filter by the Who column when you want to see one person's spending.

### What columns should an expense tracker spreadsheet have?

Five are enough for the log: date, amount, category, who paid and a short note. The summary needs four: category, budget, spent and left. Anything else — payment method, shop, receipt number — is optional, and every extra column makes daily logging a little slower.

# Multi-entity financial statement compilation

Accounting and bookkeeping clients. I design the workflows and build the tools.

## The problem

Clients with several store locations or entities send the accountants a trial balance export for each one. Every period, someone copied the values from each export into the consolidated working papers by hand, then rebuilt the financial statements from those working papers. On a 24-entity franchise group, that meant thousands of cell references to maintain and a lot of room for a pasted value to land in the wrong place.

## What I built

The work has two layers.

### Getting the numbers in

This started with one team. I built a Power Query model that read every trial balance export dropped into a folder, rolled sub-accounts up to their parent categories, and fed pivot tables that produced the same statement layout every period. Once that worked, I reused the approach for other clients.

On the franchise group, Power Query pulls each entity's trial balance export into the working papers, and SUMIFS formulas place the balances. That replaced about 3,300 lookups pointing at external workbooks and 2,600 hardcoded zeros. Before handing it over, I ran it against a full prior quarter and checked the results against the hand-built version.

### Getting the statements out

The franchise group's bank wants a quarterly combined package: a balance sheet, an income statement, a supporting schedule and a backup sheet for each entity. It used to be assembled by hand from the working paper figures.

I replaced that with a builder that lives in a single HTML file. The accountant uploads the refreshed working paper, the builder validates it, and it produces the finished package as an Excel file in the bank's layout. The layout is embedded in the builder as a template, so there's one file to maintain.

## Design decisions

The accountant keeps every accounting decision. Account mapping and accounting treatment live in the working papers, and the builder never remaps an account. Net income is calculated in the working papers and placed on the statement as supplied, so the builder never recomputes a figure the accountant already signed off on.

Periods follow how the accountant reports them. The package uses ending balances from the quarter-end trial balance on a year-to-date basis, which the accountant confirmed, instead of deriving a three-month figure by subtracting the prior quarter.

The builder validates the upload before it builds anything, so a bad or incomplete workbook stops at the door instead of producing a wrong package.

## Reusing the pattern

I used the same approach for another client's report schedules, with a Python script and an HTML version of the builder that both read a refreshed workbook and produce the schedules. A colleague runs it on their own now.

## Tools

Excel, Power Query, SUMIFS, Python, HTML and JavaScript

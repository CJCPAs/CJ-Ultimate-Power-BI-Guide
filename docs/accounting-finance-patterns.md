# Accounting and Finance Patterns

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#important-disclaimer).*

[Back to the main guide](../README.md)

Build a trial balance, a P&L, and a percentage-of-completion WIP schedule from one general ledger table. Sample files are included, so you can check your own model against the expected numbers on this page.

**How this page was checked:** the expected numbers were recomputed from the sample files with a separate Python script. The DAX was reviewed by reading, but it was **not** run in Power BI Desktop. If your result differs from a table here, stop and find out why before you use the pattern on real data.

This page is general education, not accounting advice. The company, jobs, and people are made up.

## Contents

- [1. The sample data](#1-the-sample-data)
- [2. Load and relate the tables](#2-load-and-relate-the-tables)
- [3. Checks to build first](#3-checks-to-build-first)
- [4. Trial balance](#4-trial-balance)
- [5. P&L with subtotals](#5-pl-with-subtotals)
- [6. Prior year and change columns with a calculation group](#6-prior-year-and-change-columns-with-a-calculation-group)
- [7. WIP schedule](#7-wip-schedule)
- [8. Tie the WIP to the ledger](#8-tie-the-wip-to-the-ledger)
- [Before you use this on real books](#before-you-use-this-on-real-books)

---

## 1. The sample data

A small contractor with a calendar fiscal year. Opening balances are dated December 31, 2023. Activity is posted once a quarter through December 31, 2025.

| File | One row is | Rows |
|------|------------|------|
| [gl.csv](sample-data/gl.csv) | One journal line. **Debits are positive, credits are negative** | 171 |
| [accounts.csv](sample-data/accounts.csv) | One account | 17 |
| [jobs.csv](sample-data/jobs.csv) | One job | 4 |
| [job-estimates.csv](sample-data/job-estimates.csv) | One estimate for one job, as of a date | 6 |
| [pl-layout.csv](sample-data/pl-layout.csv) | One line of the P&L, including subtotals | 7 |

Two features of the ledger matter for the formulas:
- **No closing entries are posted.** Many systems roll last year's profit into retained earnings on reports without a journal entry. Find out what yours does
- **WIP adjustments are posted only at year end.** Interim revenue in the ledger is billings, not earned revenue

## 2. Load and relate the tables

1. Click **Home** > **Get Data** > **Text/CSV**, pick a file, and click **Transform Data**. Repeat for all five
2. Rename the queries `GL`, `Accounts`, `Jobs`, `JobEstimates`, and `PLLayout`
3. Check the first row became column headers. Set `Date` and `AsOfDate` to **Date**, all money columns to **Fixed decimal number**, and `Account`, `SectionSort`, `LineOrder`, `FromSort`, and `ToSort` to **Whole number**
4. Click **Close & Apply**
5. Create the date table (**Modeling** > **New table**), then mark it as a date table:

```dax
DateTable =
ADDCOLUMNS(
    CALENDAR(DATE(2023, 1, 1), DATE(2025, 12, 31)),
    "Year", YEAR([Date]),
    "Quarter", "Q" & QUARTER([Date]),
    "YearMonth", FORMAT([Date], "YYYY-MM")
)
```

6. In Model view, create these one-to-many relationships, all with **Single** cross-filter direction:

| From (one) | To (many) |
|------------|-----------|
| `Accounts[Account]` | `GL[Account]` |
| `DateTable[Date]` | `GL[Date]` |
| `Jobs[JobID]` | `GL[JobID]` |
| `Jobs[JobID]` | `JobEstimates[JobID]` |

Leave `PLLayout` unconnected. Do **not** relate `JobEstimates` to `DateTable`: the WIP formulas look up the latest estimate on or before a date, which a relationship would block.

7. Set **Summarization** to **Don't summarize** for `Accounts[Account]`. Sort `PLLayout[Line]` by `LineOrder`

## 3. Checks to build first

Start with the base measure:

```dax
GL Net = SUM(GL[Amount])
```

Then add three checks and put them on a page you look at after each refresh:

```dax
// Journals whose lines do not add to zero. Expected: blank
Unbalanced Journals =
COUNTROWS(
    FILTER(
        VALUES(GL[JournalID]),
        ROUND([GL Net], 2) <> 0
    )
)

// Journal lines whose account is missing from the chart. Expected: blank
Unmapped GL Lines =
COUNTROWS(
    FILTER(GL, ISBLANK(RELATED(Accounts[Account])))
)

// Job cost lines posted without a valid job. Expected: blank
Job Cost Without Job =
COUNTROWS(
    FILTER(
        GL,
        GL[Account] = 5000 && ISBLANK(RELATED(Jobs[JobID]))
    )
)
```

| Check | Expected with the sample data |
|-------|-------------------------------|
| `GL Net`, no filters | 0 |
| `COUNTROWS(GL)` | 171 |
| Sum of positive amounts in `GL` | 14,010,000 |
| Number of journals, `DISTINCTCOUNT(GL[JournalID])` | 80 |
| The three check measures | blank |

A net of zero does not prove the data is complete. A whole journal can be missing and the rest still balances, so also compare row count and total debits with the source system.

## 4. Trial balance

A plain running total is wrong for a trial balance with no closing entries. Balance sheet accounts carry forward forever, but revenue and expense accounts restart each year, and their old balances belong in retained earnings.

```dax
TB Ending =
VAR EndDate = MAX(DateTable[Date])
VAR YearStart = DATE(YEAR(EndDate), 1, 1)
VAR BalanceSheet =
    CALCULATE(
        [GL Net],
        REMOVEFILTERS(DateTable),
        DateTable[Date] <= EndDate,
        KEEPFILTERS(Accounts[Statement] = "BS")
    )
VAR CurrentYearPL =
    CALCULATE(
        [GL Net],
        REMOVEFILTERS(DateTable),
        DateTable[Date] >= YearStart && DateTable[Date] <= EndDate,
        KEEPFILTERS(Accounts[Statement] = "PL")
    )
VAR PriorYearsPL =
    CALCULATE(
        [GL Net],
        REMOVEFILTERS(DateTable),
        DateTable[Date] < YearStart,
        REMOVEFILTERS(Accounts),
        Accounts[Statement] = "PL"
    )
VAR ShowsRetainedEarnings = 3100 IN VALUES(Accounts[Account])
RETURN
    BalanceSheet + CurrentYearPL + IF(ShowsRetainedEarnings, PriorYearsPL)

TB Beginning = [TB Ending] - [GL Net]

TB Debit =
SUMX(VALUES(Accounts[Account]), MAX([TB Ending], 0))

TB Credit =
SUMX(VALUES(Accounts[Account]), MAX(-[TB Ending], 0))
```

**Build it:** a Table with `Account`, `AccountName`, `TB Beginning`, `GL Net`, `TB Ending`, and a slicer on `DateTable[Year]` set to 2025.

**Expected result, year 2025** (credits in parentheses):

| Account | Name | Beginning | Activity | Ending |
|---------|------|----------:|---------:|-------:|
| 1000 | Cash | 432,000 | 8,000 | 440,000 |
| 1100 | Accounts receivable | 510,000 | 500,000 | 1,010,000 |
| 1200 | Contract assets (underbillings) | 40,000 | 80,000 | 120,000 |
| 1500 | Equipment, net | 260,000 | (40,000) | 220,000 |
| 2000 | Accounts payable | (400,000) | (350,000) | (750,000) |
| 2200 | Contract liabilities (overbillings) | (75,000) | (75,000) | (150,000) |
| 2300 | Provision for contract losses | 0 | (30,000) | (30,000) |
| 3000 | Common stock | (100,000) | 0 | (100,000) |
| 3100 | Retained earnings | (667,000) | 0 | (667,000) |
| 4000 | Contract billings | 0 | (2,600,000) | (2,600,000) |
| 4100 | Revenue - WIP adjustment | 0 | (5,000) | (5,000) |
| 5000 | Direct job costs | 0 | 2,190,000 | 2,190,000 |
| 5900 | Provision for contract losses expense | 0 | 30,000 | 30,000 |
| 6000 | Office salaries | 0 | 180,000 | 180,000 |
| 6100 | Rent and insurance | 0 | 64,000 | 64,000 |
| 6200 | Depreciation | 0 | 40,000 | 40,000 |
| 7000 | Interest expense | 0 | 8,000 | 8,000 |
| | **Total** | **0** | **0** | **0** |

`TB Debit` and `TB Credit` should both total **4,302,000**.

Look at retained earnings. The ledger account holds a $700,000 credit. The report shows $667,000 because the 2024 loss of $33,000 rolled in. Without that step the trial balance would be out by $33,000.

**Watch out:**
- **Filter to one fiscal year at a time.** `TB Beginning` is wrong when the selection spans two years, because P&L accounts restart in between
- **Other year ends:** change `YearStart`. For a June 30 year end:
  ```dax
  VAR YearStart =
      DATE(YEAR(EndDate) - IF(MONTH(EndDate) < 7, 1, 0), 7, 1)
  ```
  `TOTALYTD` needs the year end too: `TOTALYTD([GL Net], DateTable[Date], "6/30")`
- **If your system does post closing entries,** delete the `PriorYearsPL` part, or retained earnings is counted twice. Also exclude the closing journals from the P&L, or the closing month shows revenue and expense near zero
- **Account 3100 and the "BS"/"PL" codes are typed into the formula.** Change them to match your chart

## 5. P&L with subtotals

Credits are negative in the ledger, so flip the sign. Revenue becomes positive and costs negative, and every subtotal is a simple sum.

```dax
PL Amount =
- CALCULATE([GL Net], KEEPFILTERS(Accounts[Statement] = "PL"))

PL Line Amount =
VAR FromSort = SELECTEDVALUE(PLLayout[FromSort])
VAR ToSort = SELECTEDVALUE(PLLayout[ToSort])
RETURN
    IF(
        HASONEVALUE(PLLayout[Line]),
        CALCULATE(
            [PL Amount],
            KEEPFILTERS(
                Accounts[SectionSort] >= FromSort
                    && Accounts[SectionSort] <= ToSort
            )
        )
    )
```

Each layout row names the first and last section it adds up. Gross profit covers sections 10 to 20. Net income covers 10 to 60.

**Build it:** a Matrix with `PLLayout[Line]` on rows, `DateTable[Year]` on columns, and `PL Line Amount` in values. Turn off row and column totals: a total of lines that already include subtotals has no meaning, so the measure returns blank there.

**Expected result:**

| Line | 2024 | 2025 |
|------|-----:|-----:|
| Revenue | 1,175,000 | 2,605,000 |
| Cost of revenue | (940,000) | (2,220,000) |
| **Gross profit** | **235,000** | **385,000** |
| Overhead | (260,000) | (284,000) |
| **Operating income** | **(25,000)** | **101,000** |
| Other | (8,000) | (8,000) |
| **Net income** | **(33,000)** | **93,000** |

**Watch out:** a new account whose section number has no line of its own silently drops out of the detail lines. This check compares all P&L activity with the sum of the detail lines (the rows where `FromSort` equals `ToSort`). Show it on a card. It should be zero or blank for any period:

```dax
PL Layout Check =
[PL Amount]
    - SUMX(
        FILTER(ALL(PLLayout), PLLayout[FromSort] = PLLayout[ToSort]),
        [PL Line Amount]
    )
```

An account with a missing or misspelled `Statement` code is not caught here, but it does throw the trial balance total off zero.

## 6. Prior year and change columns with a calculation group

Create a [calculation group](../README.md#calculation-groups) named `PL View` with a column named `View`. Add these items in order.

**Actual**
```dax
SELECTEDMEASURE()
```

**Prior year**
```dax
CALCULATE(SELECTEDMEASURE(), SAMEPERIODLASTYEAR(DateTable[Date]))
```

**Change $**
```dax
VAR CurrentAmt = SELECTEDMEASURE()
VAR PriorAmt =
    CALCULATE(SELECTEDMEASURE(), SAMEPERIODLASTYEAR(DateTable[Date]))
RETURN
    CurrentAmt - PriorAmt
```

**Change %** (turn on **Dynamic format string** and enter `"0.0%"`)
```dax
VAR CurrentAmt = SELECTEDMEASURE()
VAR PriorAmt =
    CALCULATE(SELECTEDMEASURE(), SAMEPERIODLASTYEAR(DateTable[Date]))
RETURN
    // Blank when the sign changed or either amount is zero: no meaningful %
    IF(
        CurrentAmt * PriorAmt > 0,
        DIVIDE(CurrentAmt - PriorAmt, ABS(PriorAmt))
    )
```

**Build it:** `PLLayout[Line]` on rows, `'PL View'[View]` on columns, `PL Line Amount` in values, and a `Year` slicer set to 2025.

**Expected result:**

| Line | Actual | Prior year | Change $ | Change % |
|------|-------:|-----------:|---------:|---------:|
| Revenue | 2,605,000 | 1,175,000 | 1,430,000 | 121.7% |
| Cost of revenue | (2,220,000) | (940,000) | (1,280,000) | -136.2% |
| Gross profit | 385,000 | 235,000 | 150,000 | 63.8% |
| Overhead | (284,000) | (260,000) | (24,000) | -9.2% |
| Operating income | 101,000 | (25,000) | 126,000 | blank |
| Other | (8,000) | (8,000) | 0 | 0.0% |
| Net income | 93,000 | (33,000) | 126,000 | blank |

**How to read it:** because costs are negative, a **positive change always helps profit** and a negative change always hurts it. Overhead of -9.2% means overhead went *up* by 9.2%. Say so on the report, or readers will take it the wrong way.

Net income moved from a $33,000 loss to a $93,000 profit. Simple division by the prior number would show -381.8%, which looks like a collapse. That is why the item returns blank.

**Partial years:** in the middle of a year, a `Year` slicer compares months to date with the full prior year. Select only closed months.

## 7. WIP schedule

This is the cost-to-cost method: percent complete is cost to date divided by total estimated cost. Whether a contract qualifies for revenue over time, and whether cost is the right measure of progress, are judgments under ASC 606 that a report cannot make for you.

```dax
Job Cost to Date =
VAR EndDate = MAX(DateTable[Date])
RETURN
    CALCULATE(
        [GL Net],
        REMOVEFILTERS(DateTable),
        DateTable[Date] <= EndDate,
        Accounts[Account] = 5000
    )

Billed to Date =
VAR EndDate = MAX(DateTable[Date])
RETURN
    - CALCULATE(
        [GL Net],
        REMOVEFILTERS(DateTable),
        DateTable[Date] <= EndDate,
        Accounts[Account] = 4000
    )

// Latest estimate on or before the report date, job by job
Contract Price =
VAR EndDate = MAX(DateTable[Date])
RETURN
    SUMX(
        DISTINCT(Jobs[JobID]),
        CALCULATE(
            MAXX(
                TOPN(1, JobEstimates, JobEstimates[AsOfDate], DESC),
                JobEstimates[ContractPrice]
            ),
            JobEstimates[AsOfDate] <= EndDate
        )
    )

Est Total Cost =
VAR EndDate = MAX(DateTable[Date])
RETURN
    SUMX(
        DISTINCT(Jobs[JobID]),
        CALCULATE(
            MAXX(
                TOPN(1, JobEstimates, JobEstimates[AsOfDate], DESC),
                JobEstimates[EstTotalCost]
            ),
            JobEstimates[AsOfDate] <= EndDate
        )
    )

// Shown per job only; a blended total % is not useful
Percent Complete =
IF(
    HASONEVALUE(Jobs[JobID]),
    DIVIDE([Job Cost to Date], [Est Total Cost])
)

Earned Revenue to Date =
SUMX(
    DISTINCT(Jobs[JobID]),
    [Contract Price] * DIVIDE([Job Cost to Date], [Est Total Cost])
)

Underbilled =
SUMX(
    DISTINCT(Jobs[JobID]),
    MAX([Earned Revenue to Date] - [Billed to Date], 0)
)

Overbilled =
SUMX(
    DISTINCT(Jobs[JobID]),
    MAX([Billed to Date] - [Earned Revenue to Date], 0)
)

// The part of an expected loss not yet in the job's results
Loss Provision =
SUMX(
    DISTINCT(Jobs[JobID]),
    VAR ExpectedLoss = MAX([Est Total Cost] - [Contract Price], 0)
    VAR PctComplete = DIVIDE([Job Cost to Date], [Est Total Cost])
    RETURN
        ExpectedLoss * (1 - PctComplete)
)
```

**Build it:** a Table with `JobID` and these measures. Use a slicer that ends on December 31, 2025.

**Expected result at December 31, 2025:**

| Job | Contract price | Est. total cost | Cost to date | % complete | Earned | Billed | Underbilled | Overbilled | Loss provision |
|-----|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| A-101 | 2,000,000 | 1,600,000 | 1,600,000 | 100.0% | 2,000,000 | 2,000,000 | 0 | 0 | 0 |
| B-102 | 1,600,000 | 1,300,000 | 910,000 | 70.0% | 1,120,000 | 1,000,000 | 120,000 | 0 | 0 |
| C-103 | 900,000 | 950,000 | 380,000 | 40.0% | 360,000 | 420,000 | 0 | 60,000 | 30,000 |
| D-104 | 1,200,000 | 960,000 | 240,000 | 25.0% | 300,000 | 390,000 | 0 | 90,000 | 0 |
| **Total** | 5,700,000 | 4,810,000 | 3,130,000 | | 3,780,000 | 3,810,000 | 120,000 | 150,000 | 30,000 |

**Why the formulas go job by job:** in total, billings exceed earned revenue by only $30,000. That net figure hides $120,000 of underbillings and $150,000 of overbillings. Contract assets and contract liabilities are determined contract by contract, so the totals must be sums of the jobs, not one subtraction at the bottom.

**The loss job (C-103):** the expected loss is $900,000 - $950,000 = $50,000. At 40% complete, $20,000 is already in results ($360,000 earned less $380,000 cost). The other $30,000 is the provision, so the full $50,000 is recognized now. US GAAP keeps this rule in ASC 605-35-25, for contracts within that guidance's scope. The test may be done by contract or by performance obligation, as a policy choice; this example treats each job as one contract with one performance obligation. See [Deloitte's summary of onerous contracts](https://dart.deloitte.com/USDART/home/codification/revenue/asc606-10/roadmap-revenue-recognition/chapter-13-contract-costs/13-5-onerous-performance-obligations).

**Why estimates carry a date:** move the report date to September 30, 2025. C-103's estimate was then $810,000, so the job showed $160,000 / $810,000 = 19.8% complete and a small profit of $17,778. If you overwrite estimates in place, you lose the ability to reproduce last quarter's report or to see this profit fade.

**Watch out:**
- **Percent complete over 100%** means the estimate is stale. Do not cap it in the formula. Get a new estimate
- **Uninstalled materials, waste, and rework** may need to come out of the cost-to-cost calculation
- **Claims and unapproved change orders** should be in the contract price only when the accounting rules allow it
- **Two estimates for a job on the same date** will silently return the larger number from each column. Keep one per job per date
- **A job with costs but no estimate** earns nothing and looks overbilled. List those jobs separately

## 8. Tie the WIP to the ledger

The schedule and the ledger must agree at year end. The first measure should return zero at any date when the WIP entry has been posted:

```dax
WIP Revenue Difference =
VAR EndDate = MAX(DateTable[Date])
VAR LedgerRevenue =
    - CALCULATE(
        [GL Net],
        REMOVEFILTERS(DateTable),
        DateTable[Date] <= EndDate,
        Accounts[Section] = "Revenue"
    )
RETURN
    [Earned Revenue to Date] - LedgerRevenue

// Earned in the selected period = to date now, less to date at the start.
// The date table must include the day before the period begins.
Earned Revenue in Period =
VAR DayBefore = MIN(DateTable[Date]) - 1
RETURN
    [Earned Revenue to Date]
        - CALCULATE(
            [Earned Revenue to Date],
            REMOVEFILTERS(DateTable),
            DateTable[Date] = DayBefore
        )
```

| At December 31, 2025 | WIP schedule | Ledger | Account |
|----------------------|-------------:|-------:|---------|
| Earned revenue to date | 3,780,000 | 3,780,000 | 4000 + 4100, all years |
| Underbilled | 120,000 | 120,000 | 1200 |
| Overbilled | 150,000 | 150,000 | 2200 |
| Loss provision | 30,000 | 30,000 | 2300 |
| Earned revenue, 2025 only | 2,605,000 | 2,605,000 | P&L revenue line |

At September 30, 2025 the difference is **not** zero: the schedule shows $2,938,547 earned and the ledger shows $2,765,000, because this company adjusts only at year end. The $173,547 gap is what a quarter-end WIP entry would need to record beyond last year's entry.

## Before you use this on real books

- [ ] Row count, total debits, and total credits agree with the source system
- [ ] The trial balance in the report agrees with the trial balance printed from the ledger, account by account, for at least two periods
- [ ] You know whether your system posts closing entries, and which sign it exports for credits
- [ ] The check measures are on a page someone looks at
- [ ] Back-dated entries are picked up (see [Incremental Refresh](../README.md#incremental-refresh))
- [ ] Job cost in a subledger agrees with the ledger control account
- [ ] Pay rates, tax IDs, and names nobody needs are removed before loading
- [ ] Access is tested (see [Testing Row-Level Security](rls-testing.md))
- [ ] Someone other than the builder has reviewed the formulas

*Last updated: December 2026*

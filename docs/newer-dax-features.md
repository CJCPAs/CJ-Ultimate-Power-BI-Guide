# Newer DAX Features: Visual Calculations and User-Defined Functions

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#important-disclaimer).*

[Back to the main guide](../README.md)

Two additions that became generally available in 2026. Older articles may still call them previews.

| Feature | Status, December 2026 | Use it for |
|---------|----------------------|------------|
| [Visual calculations](#visual-calculations) | Generally available since May 2026 | Running totals, change from the prior row, share of total, in one visual |
| [User-defined functions](#user-defined-functions-udfs) | Generally available since June 2026 | One formula reused in many measures |
| [Calendar-based time intelligence](#still-in-preview-calendar-based-time-intelligence) | **Preview** | Weeks, 4-4-5, and fiscal calendars |

The examples were not run in Power BI Desktop. The numbers were calculated from the [sample data](accounting-finance-patterns.md#1-the-sample-data) with a separate script.

---

## Visual calculations

A visual calculation is DAX that lives on one visual. It works on the rows and columns you see, not on the model. Source: [Microsoft overview](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-visual-calculations-overview).

**Create one:**
1. Select the visual
2. Click **Home** > **New visual calculation**
3. Type the formula in the bar above the visual, then press Enter

### Worked example

Build a Matrix with `DateTable[Quarter]` on rows and this measure in values, filtered to 2025:

```dax
Billings = - CALCULATE([GL Net], Accounts[Account] = 4000)
```

Add three visual calculations:

```dax
Running total = RUNNINGSUM([Billings])

Change from prior quarter =
IF(
    NOT ISBLANK(PREVIOUS([Billings])),
    [Billings] - PREVIOUS([Billings])
)

Share of year = DIVIDE([Billings], COLLAPSEALL([Billings], ROWS))
```

**Expected result:**

| Quarter | Billings | Running total | Change from prior quarter | Share of year |
|---------|---------:|--------------:|--------------------------:|--------------:|
| Q1 | 460,000 | 460,000 | | 17.7% |
| Q2 | 490,000 | 950,000 | 30,000 | 18.8% |
| Q3 | 640,000 | 1,590,000 | 150,000 | 24.6% |
| Q4 | 1,010,000 | 2,600,000 | 370,000 | 38.8% |
| Total | 2,600,000 | | | 100.0% |

The shares add to 99.9% because of rounding. Format the share as a percentage. Ignore any figure in the total row of the two middle columns.

Without the `ISBLANK` test, Q1 would show a "change" of 460,000, because DAX treats a missing prior quarter as zero.

To restart a running total within each year when the rows show Year then Quarter, use `RUNNINGSUM([Billings], HIGHESTPARENT)`.

### Visual calculation or measure?

| Choose a visual calculation when | Choose a measure when |
|----------------------------------|----------------------|
| The math is about *position*: previous row, running, share of what is shown | The number must be the same on every page |
| You need it in one visual | Several visuals or reports use it |
| It is presentation | It is a figure people sign off on |

**⚠️ Position is not time.** `PREVIOUS` means the row above. If March is missing from the visual, April is compared with February. If the user sorts by amount, "previous" means the next-larger or smaller row. For prior-period comparisons in financial reports, use a measure with [time intelligence](../README.md#time-intelligence-functions).

A visual calculation can use only what is on the visual. `RELATED` and `USERELATIONSHIP` are not available. Microsoft keeps a list of current limits on the overview page linked above.

---

## User-defined functions (UDFs)

A UDF is a named formula with inputs. Write the logic once and call it from any measure. Fix it once, and every measure changes. Source: [Microsoft's UDF article](https://learn.microsoft.com/en-us/dax/best-practices/dax-user-defined-functions).

### Worked example: percent change that does not mislead

Percent change goes wrong when the prior number is zero or the sign flips. This function returns blank in those cases.

**1. Test it.** Open **DAX query view**, paste this, and click **Run**:

```dax
DEFINE
    FUNCTION PctChange = ( currentAmt : NUMERIC, priorAmt : NUMERIC ) =>
        IF(
            currentAmt * priorAmt > 0,
            DIVIDE( currentAmt - priorAmt, ABS( priorAmt ) )
        )

EVALUATE
UNION(
    ROW( "Test", "Growth 100 to 120", "Result", PctChange( 120, 100 ) ),
    ROW( "Test", "Loss to profit", "Result", PctChange( 93000, -33000 ) ),
    ROW( "Test", "No prior year", "Result", PctChange( 50000, 0 ) ),
    ROW( "Test", "Smaller loss", "Result", PctChange( -10, -40 ) )
)
```

| Test | Expected |
|------|---------|
| Growth 100 to 120 | 0.20 |
| Loss to profit | blank |
| No prior year | blank |
| Smaller loss | 0.75 (a 75% improvement) |

**2. Save it to the model.** Use the option above the function in DAX query view to add it to the model, or run this in TMDL view:

```tmdl
createOrReplace

	function PctChange = (currentAmt : NUMERIC, priorAmt : NUMERIC) =>
			IF(
				currentAmt * priorAmt > 0,
				DIVIDE(currentAmt - priorAmt, ABS(priorAmt))
			)
```

**3. Call it:**

```dax
Sales PY = CALCULATE([Total Sales], SAMEPERIODLASTYEAR(DateTable[Date]))

Sales YoY % = PctChange([Total Sales], [Sales PY])
```

### Rules worth knowing

- The model must be at compatibility level **1702 or higher**. Saving a UDF may upgrade the model, and older tools may then fail to open it. Back up first
- Names may use letters, digits, underscores, and periods. No spaces. A prefix such as `Finance.PctChange` keeps yours apart from others
- **How an input is passed changes the answer.** By default (`VAL`) the input is calculated once, before the function runs. With `EXPR` it is recalculated inside the function. If the function changes filters with `CALCULATE`, the input must be `EXPR`:

```dax
// Works: the measure is recalculated under the prior-year filter
FUNCTION PriorYear = ( amount : EXPR ) =>
    CALCULATE( amount, SAMEPERIODLASTYEAR( DateTable[Date] ) )
```

If `amount` were passed as a value here, the function would return the *current* year and label it prior year, with no error. Test each function against a number you already know.

- Do not paste functions from the internet into a financial model until you have read and tested them

Source for syntax and modes: [FUNCTION statement](https://learn.microsoft.com/en-us/dax/function-statement-dax).

---

## Still in preview: calendar-based time intelligence

This adds week-level functions such as `TOTALWTD` and `PREVIOUSWEEK`, and suits retail (4-4-5) and other fiscal calendars. Turn on **Enhanced DAX Time Intelligence** under **File** > **Options and settings** > **Options** > **Preview features**. We found no general availability notice as of December 2026. Preview features can change, so avoid them in reports you must support. Source: [Time intelligence in Desktop](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-time-intelligence).

*Last updated: December 2026*

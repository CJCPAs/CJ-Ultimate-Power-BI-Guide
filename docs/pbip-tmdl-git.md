# Project Files (PBIP), TMDL, and Git

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#important-disclaimer).*

[Back to the main guide](../README.md)

A `.pbix` file is one closed package. You cannot see what changed between two versions. A **Power BI project (PBIP)** saves the same report as a folder of text files, so you can compare versions, review changes, and undo mistakes with Git.

This page was written from search extracts of Microsoft's documentation and general knowledge. The steps and scripts were not run in Power BI Desktop, so try them on a copy.

## Do you need this?

| Your situation | Suggestion |
|----------------|------------|
| One author, simple reports | Stay with `.pbix`. Keep dated backups |
| Several authors, or numbers that others rely on | PBIP plus Git is worth learning |
| You must show who changed a formula and when | PBIP plus Git gives you that history |

`.pbix` is still the main file format. Microsoft made PBIP and developer mode generally available in 2026 ([notice, copied from the Microsoft 365 message center](https://m365admin.handsontek.net/general-availability-power-bi-developer-mode/)).

## The terms

| Term | Meaning |
|------|---------|
| **PBIP** | The project: a folder plus a small `.pbip` file you open |
| **TMDL** | Tabular Model Definition Language. Text files for tables, measures, relationships, and roles |
| **PBIR** | The text format for report pages and visuals. It is the default report format, rolled out during 2026 |
| **Git** | Software that records each saved version of text files |

## Save as a project

1. Back up the `.pbix`
2. Click **File** > **Save as**
3. Choose a **local** folder. Desktop cannot save a project directly to OneDrive or SharePoint, and a folder that OneDrive syncs can cause failed saves
4. Set the file type to **Power BI project files (\*.pbip)** and save

You get a structure like this:

```
SalesReport.pbip                      <- open this file
.gitignore                            <- created if there is none
SalesReport.Report/
    definition.pbir                   <- points to the semantic model
    definition/                       <- pages and visuals
SalesReport.SemanticModel/
    definition.pbism
    definition/
        model.tmdl
        relationships.tmdl
        expressions.tmdl              <- shared queries and parameters
        functions.tmdl                <- DAX user-defined functions, if any
        roles/                        <- RLS roles, if any
        tables/
            Sales.tmdl                <- columns, measures, and the query
    .pbi/
        cache.abf                     <- YOUR DATA. Never commit this
        localSettings.json
```

Sources: [projects overview](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview), [semantic model folder](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-dataset), [report folder](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-report).

## Before the first commit: keep data and secrets out

The default `.gitignore` excludes `cache.abf` and `localSettings.json`. Check that it contains these lines:

```
**/.pbi/localSettings.json
**/.pbi/cache.abf
```

That covers the cached data. It does **not** cover values stored in the definitions themselves. Search the project for:
- Passwords, keys, and tokens in queries or parameters
- Tables made with **Enter data**: the values are stored in the query
- Names picked in slicers and filters: report files can store the selected values
- Emails or names typed into RLS role filters
- Server names and file paths, if your policy treats those as confidential

Use a **private** repository for work files. Deleting a secret in a later commit does not remove it from the history, so if one gets in, change the password or key.

Sensitivity labels are not supported in projects. If your organization requires labels, ask before you convert.

## The basic Git routine

Install [Git](https://git-scm.com), then in the project folder:

```bash
git init
git status            # look at the list: cache.abf must NOT be here
git add .
git commit -m "Baseline: sales report before margin change"
```

For each change:

```bash
git switch -c fix-gross-margin        # work on a separate branch
# ...edit in Desktop, save, and check the totals...
git diff                              # read what changed
git add .
git commit -m "Gross margin: exclude freight. Tied to June GL."
```

Then ask a colleague to review before you merge. A changed measure looks like this, which is far easier to review than two `.pbix` files:

```diff
 	measure 'Gross Margin %' =
-			DIVIDE([Revenue] - [Cost], [Revenue])
+			DIVIDE([Revenue] - [Cost] - [Freight], [Revenue])
 		formatString: 0.0%
```

**Tips:**
- Save in Desktop before you commit. Close Desktop before you pull or switch branches, then reopen the project. Desktop does not pick up outside changes while it is open
- Commit one idea at a time, and say how you checked the numbers
- A fresh copy from Git has no data. Open the `.pbip` and click **Refresh**
- If two people change the same page or table, you will have to merge text by hand. Agree who works on what

## TMDL view

TMDL view, on the left edge of Desktop, lets you script model changes as text. It has been generally available in Desktop since September 2025. It works with ordinary `.pbix` files too. Source: [TMDL view](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-tmdl-view).

1. Open TMDL view
2. Drag a table or measure from the Data pane onto the editor. Its script appears
3. Edit the script, or paste one
4. Preview the changes, then click **Apply**

**Example: a calculation group in one step.** It needs a date table named `DateTable` and at least one measure. Turn on the model setting **Discourage implicit measures** first: calculation groups require it, and unlike Model view, a script may fail instead of prompting you. Indentation must be tabs, and it matters.

```tmdl
createOrReplace

	table 'Time View'

		calculationGroup
			precedence: 1

			calculationItem Actual = SELECTEDMEASURE()

			calculationItem YTD = TOTALYTD(SELECTEDMEASURE(), DateTable[Date])

			calculationItem 'Prior year' = CALCULATE(SELECTEDMEASURE(), SAMEPERIODLASTYEAR(DateTable[Date]))

		column View
			dataType: string
			summarizeBy: none
			sourceColumn: Name
			sortByColumn: Ordinal

		column Ordinal
			dataType: int64
			summarizeBy: sum
			sourceColumn: Ordinal
```

If Desktop objects to the script, build one item in [Model view](../README.md#creating-calculation-groups), drag it into TMDL view, and copy the pattern it shows. The layout above follows the example in Microsoft's [calculation groups](https://learn.microsoft.com/en-us/power-bi/transform-model/calculation-groups) article.

**⚠️ `createOrReplace` replaces the whole object.** If you script a table with only one measure, the other measures in that table are removed. Script the full object first, then edit it.

## Connecting a workspace to Git

You do not need a paid plan to keep PBIP files in Git on your computer or on a Git host. Connecting a *workspace* directly to GitHub or Azure DevOps is a separate Fabric feature. It needs a Fabric or Premium capacity; Microsoft pages also mention Premium Per User for Power BI items, so check [the current requirements](https://learn.microsoft.com/en-us/fabric/cicd/git-integration/git-get-started) for your plan. An admin must turn it on.

*Last updated: December 2026*

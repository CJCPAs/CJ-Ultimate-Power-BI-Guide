# Testing Row-Level Security

*Educational only, provided "as is." Not professional advice. See the [full disclaimer](../README.md#important-disclaimer).*

[Back to the main guide](../README.md) | [How to create roles](../README.md#row-level-security-rls)

A role that looks right in Desktop can still show the wrong people the wrong rows. This page gives you a test plan with expected numbers. It uses the [sample contractor data](accounting-finance-patterns.md#1-the-sample-data).

**How this page was checked:** the expected numbers were recomputed from the sample files with a separate Python script. The role was not run in Power BI.

## The rule that catches most people

RLS limits only people who read the content: the workspace **Viewer** role, or an app or share link without edit rights. Workspace **Admins, Members, and Contributors see every row**. Source: [Row-level security in Power BI](https://learn.microsoft.com/en-us/power-bi/enterprise/service-admin-rls).

## Set up the example

Project managers should see only their own jobs. Create a role named `Project managers` with this filter on the **Jobs** table:

```dax
[ManagerEmail] = USERPRINCIPALNAME()
```

The filter is on `Jobs`, so it flows to both `GL` and `JobEstimates`.

## Write down the answers before you test

Work these out from the source data, not from the report. For December 31, 2025:

| Measure | Pat (A-101, C-103) | Sam (B-102, D-104) | No role |
|---------|---:|---:|---:|
| Job Cost to Date | 1,980,000 | 1,150,000 | 3,130,000 |
| Billed to Date | 2,420,000 | 1,390,000 | 3,810,000 |
| Earned Revenue to Date | 2,360,000 | 1,420,000 | 3,780,000 |
| Loss Provision | 30,000 | 0 | 30,000 |

Pat plus Sam equals the total, so no job is missing from both and none is shown to both.

## Test in Desktop

1. Click **Modeling** > **View as**
2. Check **Other user** and type `pat@example.com`
3. Check the `Project managers` role, then click **OK**
4. Compare each measure with the table
5. Repeat for `sam@example.com`
6. Repeat with an address that is in **no** row, such as `nobody@example.com`. Every measure should be blank
7. Click **Stop viewing**

Check the rows that belong to no job. Overhead, cash, and equity lines have a blank `JobID`. A project manager should not see them, so an overhead total should be blank in each test. If it is not, stop and fix the model before you publish.

## Test in the Service

1. Publish, then open the semantic model's **Security** page and add users or groups to the role. Microsoft 365 groups cannot be added; use a security group, distribution group, or mail-enabled group
2. Click **...** next to the role > **Test as role**. This does not work for dashboards, or for DirectQuery models that use single sign-on
3. Have one real Viewer per role sign in and read you the totals
4. Have someone with report access but **no** role try to open it. They should get no data

Source for steps 1 and 2: [RLS documentation](https://learn.microsoft.com/en-us/power-bi/enterprise/service-admin-rls) and [RLS guidance](https://learn.microsoft.com/en-us/power-bi/guidance/rls-guidance).

## Problems this will find

| What you see | Likely cause |
|--------------|--------------|
| Everyone sees everything | They are Contributors or higher, not Viewers |
| A user sees nothing | Their sign-in name differs from the email in your table. Put `USERPRINCIPALNAME()` in a card to see it |
| Budget or payroll is visible to all | The filter is on one fact table, and the other has no path from it |
| Share of total shows 100% | DAX cannot remove a security filter, so `ALL()` returns the total of what the user may see, not the company total. See [SQLBI on percentages with RLS](https://www.sqlbi.com/articles/computing-accurate-percentages-with-row-level-security-in-power-bi/) |
| The trial balance is out of balance | Expected. A filtered ledger is not complete. Do not give a job-level role the trial balance page |

## What RLS does not protect

- The `.pbix` file. Anyone who has it can read all the data
- Exports and screenshots that a permitted person passes on
- Column or measure names. To hide those, look at object-level security
- **Publish to web.** Reports with RLS are not supported there, and you should [never use it for private data](../README.md#sharing)

## Keep it working

- [ ] Retest after any change to relationships, roles, or tables
- [ ] Retest when a person changes jobs or leaves
- [ ] Review workspace members each quarter and remove edit rights nobody needs
- [ ] Keep a dated record: who tested, which role, expected total, actual total

*Last updated: December 2026*

# DAX measures – Council Spending Dashboard

Exported from the final `Council_Spending_Dashboard.pbix` (16 Dec 2026). 69 measures. All live in the `Council_Spending_final` table except `Funnel Rows`, which is in `Cleaning Stages`.

**Rules used by every measure:** Recorded Spend = Paid + Approved + Pending + Under Review (Cancelled excluded). Pending Spend = Approved + Pending + Under Review (recorded but not yet paid).

**Two row counts – not duplicates:** `Transactions` counts all accepted rows including Cancelled (49,570); `Transaction Count` excludes Cancelled (39,834). `Cancelled Value` is a one-line alias of `Cancelled Spend`.

## Core spend measures

### Recorded Spend

```dax
Recorded Spend =
CALCULATE (
    SUM ( Council_Spending_final[actual_spend_gbp] ),
    Council_Spending_final[payment_status] <> "Cancelled"
)
```

### Paid Spend

```dax
Paid Spend =
CALCULATE ( SUM ( Council_Spending_final[actual_spend_gbp] ), Council_Spending_final[payment_status] = "Paid" )
```

### Pending Spend

```dax
Pending Spend =
CALCULATE ( SUM ( Council_Spending_final[actual_spend_gbp] ), Council_Spending_final[payment_status] IN { "Approved", "Pending", "Under Review" } )
```

### Budget

```dax
Budget =
CALCULATE ( SUM ( Council_Spending_final[budget_amount_gbp] ), Council_Spending_final[payment_status] <> "Cancelled" )
```

### Spend Amount

```dax
Spend Amount =
SUM ( Council_Spending_final[actual_spend_gbp] )
```

### Cancelled Spend

```dax
Cancelled Spend =
CALCULATE ( SUM ( Council_Spending_final[actual_spend_gbp] ), Council_Spending_final[payment_status] = "Cancelled" )
```

### Cancelled Value

*Alias of `Cancelled Spend`, kept only because the Data Quality card was built on this name. Same value; no separate logic.*

```dax
Cancelled Value =
[Cancelled Spend]
```

### High Value Spend

```dax
High Value Spend =
CALCULATE ( [Recorded Spend], Council_Spending_final[actual_spend_gbp] >= 100000 )
```

### Other Recorded Spend

```dax
Other Recorded Spend =
[Recorded Spend] - [High Value Spend]
```

### Variance £

```dax
Variance £ =
[Recorded Spend] - [Budget]
```

### Transaction Count

*Counts **recorded rows only – Cancelled excluded** (39,834). This is the "Transaction Count" card on the Overview page.*

```dax
Transaction Count =
CALCULATE (
    COUNTROWS ( Council_Spending_final ),
    Council_Spending_final[payment_status] <> "Cancelled"
)
```

### Transactions

*Counts **all accepted rows, including Cancelled** (49,570). Same count as the footer "n = 49,570 accepted rows".*

```dax
Transactions =
COUNTROWS ( Council_Spending_final )
```

## Percentages

### Paid %

```dax
Paid % =
DIVIDE ( [Paid Spend], [Recorded Spend] )
```

### Pending %

```dax
Pending % =
DIVIDE ( [Pending Spend], [Recorded Spend] )
```

### Under Review %

```dax
Under Review % =
DIVIDE ( CALCULATE ( SUM ( Council_Spending_final[actual_spend_gbp] ), Council_Spending_final[payment_status] = "Under Review" ), [Recorded Spend] )
```

### Not Under Review %

```dax
Not Under Review % =
1 - [Under Review %]
```

### Budget Used %

```dax
Budget Used % =
DIVIDE ( [Recorded Spend], [Budget] )
```

### Variance %

```dax
Variance % =
DIVIDE ( [Recorded Spend] - [Budget], [Budget] )
```

### Under Budget Bar

```dax
Under Budget Bar =
- [Variance %]
```

### Councils Under Budget %

```dax
Councils Under Budget % =
VAR CouncilList = ALLSELECTED ( Council_Spending_final[Council Short] ) RETURN DIVIDE ( COUNTROWS ( FILTER ( CouncilList, [Variance %] < 0 ) ), COUNTROWS ( CouncilList ) )
```

## Suppliers and procurement

### Supplier Share %

```dax
Supplier Share % =
DIVIDE ( [Recorded Spend], CALCULATE ( [Recorded Spend], ALLSELECTED ( Council_Spending_final[supplier_name] ) ) )
```

### Named Suppliers

```dax
Named Suppliers =
CALCULATE ( DISTINCTCOUNT ( Council_Spending_final[supplier_name] ), Council_Spending_final[supplier_name] <> "Not recorded" )
```

### Largest Supplier Share

```dax
Largest Supplier Share =
MAXX ( ALLSELECTED ( Council_Spending_final[supplier_name] ), [Supplier Share %] )
```

### Largest Supplier Name

```dax
Largest Supplier Name =
VAR t = TOPN ( 1, ALLSELECTED ( Council_Spending_final[supplier_name] ), [Supplier Share %], DESC )
RETURN MAXX ( t, Council_Spending_final[supplier_name] )
```

### Direct Award %

```dax
Direct Award % =
DIVIDE ( CALCULATE ( [Recorded Spend], Council_Spending_final[procurement_method] = "Direct Award" ), [Recorded Spend] )
```

### Not Direct Award %

```dax
Not Direct Award % =
1 - [Direct Award %]
```

### Procurement Share %

```dax
Procurement Share % =
DIVIDE ( [Recorded Spend], CALCULATE ( [Recorded Spend], ALLSELECTED ( Council_Spending_final[procurement_method] ) ) )
```

### Supplier Not Recorded %

```dax
Supplier Not Recorded % =
DIVIDE ( CALCULATE ( [Recorded Spend], Council_Spending_final[supplier_name] = "Not recorded" ), [Recorded Spend] )
```

## Data quality and row counts

### Accepted Rows

```dax
Accepted Rows =
COUNTROWS ( ALL ( Council_Spending_final ) )
```

### Rejected Rows

```dax
Rejected Rows =
CALCULATE ( COUNTROWS ( Council_exceptions ), LEFT ( Council_exceptions[Row_Status], 8 ) = "Rejected" )
```

### Review Rows

```dax
Review Rows =
CALCULATE ( COUNTROWS ( Council_exceptions ), LEFT ( Council_exceptions[Row_Status], 6 ) = "Review" )
```

### Source Rows

```dax
Source Rows =
[Accepted Rows] + COUNTROWS ( Council_exceptions )
```

### Missing Supplier Rows

```dax
Missing Supplier Rows =
CALCULATE ( COUNTROWS ( Council_Spending_final ), REMOVEFILTERS ( Council_Spending_final ), Council_Spending_final[missing_supplier_flag] = 1 )
```

### Data Accepted %

```dax
Data Accepted % =
DIVIDE ( COUNTROWS ( ALL ( Council_Spending_final ) ), COUNTROWS ( ALL ( Council_Spending_final ) ) + COUNTROWS ( Council_exceptions ) )
```

### Not Accepted %

```dax
Not Accepted % =
1 - [Data Accepted %]
```

### Funnel Rows

```dax
Funnel Rows =
SWITCH ( SELECTEDVALUE ( 'Cleaning Stages'[Stage] ), "Source rows - 100%", [Source Rows], "Valid date", [Source Rows] - [Rejected Rows], "Not held for review", [Accepted Rows], "Supplier recorded", [Accepted Rows] - [Missing Supplier Rows] )
```

## Dynamic titles, labels and colours

### Council Title

```dax
Council Title =
VAR Top1 = TOPN ( 1, ALLSELECTED ( Council_Spending_final[Council Short] ), [Variance %], ASC )
RETURN MAXX ( Top1, Council_Spending_final[Council Short] ) & " is furthest under budget"
```

### Council Bar Colour

```dax
Council Bar Colour =
VAR MinVar = MINX ( ALLSELECTED ( Council_Spending_final[Council Short] ), [Variance %] )
RETURN IF ( [Variance %] = MinVar, "#3E2398", "#6C3FD1" )
```

### Council Subtitle

```dax
Council Subtitle =
VAR yrs = VALUES ( Council_Spending_final[Financial Year] )
RETURN "Variance % by council · " & IF ( COUNTROWS ( yrs ) = COUNTROWS ( ALL ( Council_Spending_final[Financial Year] ) ), "All years", CONCATENATEX ( yrs, Council_Spending_final[Financial Year], ", ", Council_Spending_final[Financial Year], ASC ) )
```

### Treemap Label Colour

```dax
Treemap Label Colour =
IF (
    SELECTEDVALUE ( Council_Spending_final[funding_source] ) IN { "Capital Programme", "Housing Fund" },
    "#FFFFFF",
    "#1E1640"
)
```

### Under Review Subtitle

```dax
Under Review Subtitle =
FORMAT (
    CALCULATE ( SUM ( Council_Spending_final[actual_spend_gbp] ), Council_Spending_final[payment_status] = "Under Review" ) / 1000000,
    "£#,0.0"
) & "M waiting for a decision"
```

### Matrix Title

```dax
Matrix Title =
VAR t = TOPN ( 1, SUMMARIZE ( ALLSELECTED ( Council_Spending_final ), Council_Spending_final[Council Short], Council_Spending_final[department] ), CALCULATE ( [Variance £] ), ASC )
RETURN "Largest £ underspend: " & MAXX ( t, Council_Spending_final[Council Short] & " " & Council_Spending_final[department] & " " & FORMAT ( CALCULATE ( [Variance £] ) / 1000000, "£#,0.00" ) & "M (" & FORMAT ( CALCULATE ( [Transaction Count] ), "#,0" ) & " rows)" ) & " – within normal variation"
```

### Matrix Subtitle

```dax
Matrix Subtitle =
VAR yrs = VALUES ( Council_Spending_final[Financial Year] )
RETURN "Variance % by council and department · " & IF ( COUNTROWS ( yrs ) = COUNTROWS ( ALL ( Council_Spending_final[Financial Year] ) ), "All years", CONCATENATEX ( yrs, Council_Spending_final[Financial Year], ", ", Council_Spending_final[Financial Year], ASC ) )
```

### Biggest gap

```dax
Biggest gap =
MINX ( SUMMARIZE ( ALLSELECTED ( Council_Spending_final ), Council_Spending_final[Council Short], Council_Spending_final[department] ), CALCULATE ( [Variance %] ) )
```

### Largest overspend

```dax
Largest overspend =
MAXX ( SUMMARIZE ( ALLSELECTED ( Council_Spending_final ), Council_Spending_final[Council Short], Council_Spending_final[department] ), CALCULATE ( [Variance %] ) )
```

### Cells over budget

```dax
Cells over budget =
VAR CellList = SUMMARIZE ( ALLSELECTED ( Council_Spending_final ), Council_Spending_final[Council Short], Council_Spending_final[department] ) RETURN FORMAT ( COUNTROWS ( FILTER ( CellList, CALCULATE ( [Variance %] ) > 0 ) ), "0" ) & " of " & FORMAT ( COUNTROWS ( CellList ), "0" )
```

### Biggest gap where

```dax
Biggest gap where =
VAR t = TOPN ( 1, SUMMARIZE ( ALLSELECTED ( Council_Spending_final ), Council_Spending_final[Council Short], Council_Spending_final[department] ), CALCULATE ( [Variance %] ), ASC )
RETURN MAXX ( t, Council_Spending_final[Council Short] & " · " & Council_Spending_final[department] )
```

### Largest overspend where

```dax
Largest overspend where =
VAR t = TOPN ( 1, SUMMARIZE ( ALLSELECTED ( Council_Spending_final ), Council_Spending_final[Council Short], Council_Spending_final[department] ), CALCULATE ( [Variance %] ), DESC )
RETURN MAXX ( t, Council_Spending_final[Council Short] & " · " & Council_Spending_final[department] )
```

### Councils under budget

```dax
Councils under budget =
VAR CouncilList = ALLSELECTED ( Council_Spending_final[Council Short] ) RETURN FORMAT ( COUNTROWS ( FILTER ( CouncilList, [Variance %] < 0 ) ), "0" ) & " of " & FORMAT ( COUNTROWS ( CouncilList ), "0" )
```

### Dept Bar Colour

```dax
Dept Bar Colour =
VAR MinVar = MINX ( ALLSELECTED ( Council_Spending_final[department] ), [Variance %] ) RETURN IF ( [Variance %] = MinVar, "#3E2398", "#6C3FD1" )
```

### Dept Title

```dax
Dept Title =
VAR TopDept = TOPN ( 1, ALLSELECTED ( Council_Spending_final[department] ), [Variance %], ASC ) RETURN MAXX ( TopDept, Council_Spending_final[department] ) & " is furthest under budget"
```

### Dept Subtitle

```dax
Dept Subtitle =
VAR yrs = VALUES ( Council_Spending_final[Financial Year] )
RETURN "Variance % by department · " & IF ( COUNTROWS ( yrs ) = COUNTROWS ( ALL ( Council_Spending_final[Financial Year] ) ), "All years", CONCATENATEX ( yrs, Council_Spending_final[Financial Year], ", ", Council_Spending_final[Financial Year], ASC ) )
```

### Supplier Bar Colour

```dax
Supplier Bar Colour =
IF ( SELECTEDVALUE ( Council_Spending_final[supplier_name] ) = "Not recorded", "#A8A3B8", IF ( [Supplier Share %] = MAXX ( ALLSELECTED ( Council_Spending_final[supplier_name] ), [Supplier Share %] ), "#3E2398", "#6C3FD1" ) )
```

### DA Bar Colour

```dax
DA Bar Colour =
IF ( [Direct Award %] = MAXX ( ALLSELECTED ( Council_Spending_final[Council Short] ), [Direct Award %] ), "#EB6834", "#F3A27F" )
```

### Supplier Title

```dax
Supplier Title =
"Largest supplier takes " & FORMAT ( [Largest Supplier Share], "0.0%" ) & " of spend"
```

### Procurement Title

```dax
Procurement Title =
"Direct Award is " & FORMAT ( [Direct Award %], "0.0%" ) & " of spend"
```

### DA Council Title

```dax
DA Council Title =
VAR TopC = TOPN ( 1, ALLSELECTED ( Council_Spending_final[Council Short] ), [Direct Award %], DESC ) RETURN MAXX ( TopC, Council_Spending_final[Council Short] ) & " uses Direct Award most"
```

### Largest Supplier Share Text

```dax
Largest Supplier Share Text =
FORMAT ( [Largest Supplier Share], "0.0%" )
```

### Direct Award Text

```dax
Direct Award Text =
FORMAT ( [Direct Award %], "0.0%" )
```

### Supplier Not Recorded Text

```dax
Supplier Not Recorded Text =
FORMAT ( [Supplier Not Recorded %], "0.0%" )
```

### Source Rows Text

```dax
Source Rows Text =
FORMAT ( [Source Rows], "#,0" )
```

### Rejected Rows Text

```dax
Rejected Rows Text =
FORMAT ( [Rejected Rows], "#,0" )
```

### Accepted Rows Text

```dax
Accepted Rows Text =
FORMAT ( [Accepted Rows], "#,0" )
```

### Review Rows Text

```dax
Review Rows Text =
FORMAT ( [Review Rows], "#,0" )
```

### Missing Supplier Rows Text

```dax
Missing Supplier Rows Text =
FORMAT ( [Missing Supplier Rows], "#,0" )
```

### Funnel Label Colour

```dax
Funnel Label Colour =
IF ( SELECTEDVALUE ( 'Cleaning Stages'[Stage] ) IN { "Source rows - 100%", "Valid date" }, "#FFFFFF", "#1E1640" )
```

### Cancelled Title

```dax
Cancelled Title =
"£" & FORMAT ( [Cancelled Spend] / 1000000, "#,0.0" ) & "M cancelled, kept out of every total"
```

### Missing Supplier Rate Text

```dax
Missing Supplier Rate Text =
FORMAT ( DIVIDE ( SUM ( Council_Spending_final[missing_supplier_flag] ), COUNTROWS ( Council_Spending_final ) ), "0.0%" )
    & "  (" & FORMAT ( SUM ( Council_Spending_final[missing_supplier_flag] ), "#,0" ) & " rows)"
```

### Footer Text

```dax
Footer Text =
"Run 30 Nov 2026 · n = " & FORMAT ( COUNTROWS ( Council_Spending_final ), "#,0" ) & " accepted rows · Recorded excl. Cancelled · Pending = unpaid"
```

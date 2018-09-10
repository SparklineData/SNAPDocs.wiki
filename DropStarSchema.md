<!-- --- title: Drop Star Schema -->

### Grammar
```text
DROP STAR SCHEMA [ON] <fact-table>
```

### Description
Command to *drop* a **StarSchema** on a FactTable.

###Checks
- StarSchema cannot be dropped, if there are `SNAP Indexes` defined on the Fact Table.

### Examples
```sql
drop star schema on lineitem_small
```
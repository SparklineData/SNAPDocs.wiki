To add data to the SNAP Qube, we must insert from the Fact table into the newly created Qube.

```sql
insert overwrite OLAP index <snap-qube> of <fact-table>
```
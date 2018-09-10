### Grammar
```sql
CLEAR [ ALL ] OLAP INDEX SEGMENTS <snap-qube> OF <fact-table> [ LISTONLY ]
```

### Description
Use to clear _disk caches_ on executor hosts. When **ALL** is specified, will clear all cached files; otherwise only 
files of _older_ segments will be removed.
### Examples
```sql
-- to clear older files
clear olap index segments snap_index on fact_table;

-- to clear all files
clear ALL olap index segments snap_index of fact_table
```

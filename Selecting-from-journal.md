## Selecting rows

* Select entire journal. All columns and all rows from journal 'events'

```sql
events
```

* Select subset of columns from 'events'

```sql
select col1, col2, col3 from events
```

* Select subset of rows from 'events'

```sql
events where col1 > 10
```
or
```sql
select col1, col2 from events where col1 > 10
```

* Aliasing columns in select
```sql
select col1 a, col2 b from events
```

* Aliasing journal in select
```sql
select a.col1, a.col2 from events a
```

## Searching journal

`where` clause supports comparison operators, functions, logical expressions and brackets, for example:

```sql
events where (col1 > 10 and col2 < 1.25) or col3 = 'bunny'
```


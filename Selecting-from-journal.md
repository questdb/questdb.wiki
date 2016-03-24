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

| Comparison operators | Description                                        |
| ---------------------| -------------------------------------------------- |
| >                    | Greater than. Applicable to all numeric data types |
| >=                   | Greater or equal                                   |
| <                    | Less than                                          |
| <=                   | Less than or equal                                 |
| =                    | Equal                                              |
| ~                    | Regex match                                        |
| in                   | String or symbol in list of values                 |
| !=                   | Not equal                                          |
| and                  | Boolean _and_ of two operands                      |
| or                   | Boolean _or_ of two operands                       |
| not                  | Boolean _not_ of right operand                     |

```sql
select tenor, ewma(0.7, (bid-ask)*0.5) from events where ccy = 'EURUSD' and timestamp = '2016-03-23;24h;2' sample by 1d
```

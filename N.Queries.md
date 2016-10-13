## introduction

QuestDB support dialect of SQL language that is very close to ANSI SQL. We simplified some of commonly used constructs, such as `select * from x` is simply `x` and
`select a, sum(b) from x group by a` is `select a, sum(b) from x`. We made QuestDB dialect is case-sensitive. We also added time series extensions such as `select a, sum(b) from x sample by 1d`
and interval queries.

## data types

(make a table)
byte = 8 bit signed integer
short = 16 bit signed integer
int = 32 bit signed integer
long = 64 bit signed integer
date = 64 bit integer, stored as number of millis since 1 Jan 1970
float = 32 bit IEEE-754 floating point value
double = 64 bit IEEE-754 floating point value
symbol = string value stored as `int` and conversion hash table
string = stored as sequence of 16-bit characters up to 0x7fffffff characters long
binary = BLOB
  
## select entire table

```sql
customers
```

This is a shorthand for

```sql
select * from customers
```

## select a list of columns

```sql
select firstName, lastName from customers
```

## filters

```sql
customers where a = 10 and (b > c or c > d) 
```
supported list of operators:

(make a table)
| =  | equals
| != | not equals
| >, >=, <, <= | numerical comparison
| ~ | regex match
| in | matches column values against a list of constants, `customers where name in ('John', 'Erik')
| and, or, ! | boolean operators

## interval filtering

`timestamp = <INTERVAL>` is treated as interval search. (see "Declaring timestamps")


Simple interval:

`2016` = selects year 2016 data
`2016-03` = selects March 2016 data
`2016-03-10` = selects 10 March 2016 data
`2016-03-10T14` = selects data between 14:00 and 14:59 on 10 March 2016
`2016-03-10T14:20` = selects one minute worth of data between 14:20:00 and 14:20:59 on 10 March 2016
`2016-03-10T14:20:33` = selects one second worth of data
`2016-03-10T14:20:33.560Z` = selects exact timestamp
 
Extended interval:
 
`2016-03-10;48h' = selects data between 2016-03-10T00:00:00.00Z and 2016-03-12T23:59:59.999Z

48h is range. It is converted to milliseconds and added to start timestamp to create T1 < x < T2 search
  
Multiple intervals:
  
`2016-03-10T10;1h;24h;3'

This is interpreted as follows: initial range is 2016-03-10T10:00:00.000Z to 2016-03-10T10:59:59.999Z. It is
extended by 1h to 2016-03-10T10:00:00.000Z to 2016-03-10T11:59:59.999Z. Then it is cloned 3 times by offsetting
interval by 24h. Result intervals would be:

2016-03-10T10:00:00.000Z to 2016-03-10T11:59:59.999Z
2016-03-11T10:00:00.000Z to 2016-03-11T11:59:59.999Z
2016-03-12T10:00:00.000Z to 2016-03-12T11:59:59.999Z
2016-03-13T10:00:00.000Z to 2016-03-13T11:59:59.999Z
  
## Ordering

QuestDB implements standard `order by` clause, for example:

`x order by n desc` for single column and  `x order by a asc, b desc, c` for multiple columns.

## Sub-queries

Any query in brackets is treated like a real table. There is no limitation on what you can do with sub-queries.
Example of sub-queries

(x where a > 10) order by b

Note that optimiser will aggressively optimise sub-queries by moving filters and order by clauses inside and possibly
removing sub-query altogether. This is done by computer so it doesn't have to be done by human. 

## Aggregation

QuestDB aggregation SQL does not require `group by` clause, nor does optimiser support it. Aggregation is done automatically
by analyzing select clause for aggregation functions. Optimiser keys values of aggregation functions by non-aggregation fields
or functions.

`select a, sum(b) from x`

Aggregation functions can be combined in arithmetic expression without use of sub-query:

`select a, sum(b)/count(b) from x`

However to filter on results of aggregation sub-query is necessary:
 
`(select a, sum(b) sum from x) where sum > 10000`

## Re-sampling

QuestDB supports re-sampling of data by timestamp replacing sampled values with values of aggregation functions.
  
`select timestamp, a, avg(b) from x sample by 1d`
  
Sampled values are keyed on rounded timestamp value and values of `a` column. Above query produces daily averages of `b`
for every value of `a`.

## Joins

Cross joins do not have join column

`a cross join b`

Left joins can use simplified notation if join column names are the same in both tables:

`a join b on (x)`

In case join column names are different, extended notation is supported

`a join b on a.x = b.y`

Outer joins use `outer` keyword:

`a outer join b on (x)`

QuestDB supports unlimited number of join tables:

`a join b on (x) join c on (y) join d on (z) where a.x > b.y`

Optimiser automatically arranges tables in correct and optimal join order so human doesn't have to.

You can of course also join sub-queries.

## `with` clause support

To simplify query syntax and help with reuse of sub-queries QuestDB supports `with` clause:

`with x as ( y order by a ) z join x on (b)`

Using `with` clause is a matter of convenience. There is no difference in performance between `with` and sub-queries.
  
## selecting `latest` data

To query chronologically latest data for all values of `a`

`x latest by a`

column `a.x` has to be indexed. See (creating table with indexes)

## analytical clauses

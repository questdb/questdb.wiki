## introduction

QuestDB support dialect of SQL language that is very close to ANSI SQL. We simplified some of commonly used constructs, such as `select * from x` is simply `x` and
`select a, sum(b) from x group by a` is `select a, sum(b) from x`. We made QuestDB dialect is case-sensitive. We also added time series extensions such as `select a, sum(b) from x sample by 1d`
and interval queries.

## data types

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

| =  | equals
| != | not equals
| >, >=, <, <= | numerical comparison
| ~ | regex match
| in | matches column values against a list of constants, `customers where name in ('John', 'Erik')
| and, or, ! | boolean operators

`timestamp = <CONSTANT>` is treated as interval search. `timestamp` is a `date` column data is ordered by. 
Column name can be anything as long as this column is declared to be the timestamp of data. Declaration can
be done at table creation time or at runtime using `timestamp()` clause

`customers timestamp(timestamp) where timestamp = '2016'`
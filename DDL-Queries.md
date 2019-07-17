### Create blank table

```sql
create table MyTable (
  column1 byte,
  column2 short,
  column3 int,
  column4 long,
  column5 float,
  column6 double,
  column7 date,
  column8 timestamp
  column9 string,
  column10 symbol,
  column11 binary
)
```

Symbols can have additional storage options:

```sql
create table MyTable (
  column10 symbol capacity 16 cache index capacity 2048
)
```

`capacity 16` advises the storage engine about the number of distinct values for this column. This advice affects the choice of storage parameters, which in turn affects the column's read and write performance. Under-allocating will cause performance degradation. Over-allocating will increase disk space consumption.

`index` flag will result in the storage engine maintaining _bitmap_ index of rows for every value of a symbol. Having an index will slightly decrease the write performance of the underlying column. However, it can increase the performance of some read operations. The SQL optimizer will make use of indexes automatically.

`index capacity 2048` advises storage engine about the number of rows in index against each value of a symbol.

### Add column

```sql
alter table <table_name> add column <column_name> <type> [, <column_name> <type>]
```

#### arguments
_table_name_ is the name of an existing table. If the table name contains spaces name should be in double-quotes. The server will attempt to acquire writer for this operation. "table is busy" error is thrown when the acquisition is unsuccessful.

_column_name_ is the name of the table column to be added. Column name is case sensitive and must be unique for the table. "duplicate column" error is thrown when the column name is non-unique.

_type_ is one of the types described in the table above.

#### remarks

Adding a single column is an atomic operation. Every precaution is taken to make column addition safe for existing table data. There is enough recovery information created beforehand to make sure the system will auto-recover from hardware failures. When new column added successfully it will contain NULL values for the existing table rows. All existing read queries against the affected table continue to run as normal.

Adding column is a relatively lightweight operation. It doesn't lock-out readers and produces minimal disk writes. Filling existing rows with NULL values is entirely virtual and result in no additional disk writes.

Adding multiple columns is non-atomic and it works until the first failure. In that when the second column add fails first column add might succeed.

#### example

```sql
alter table my_table add column my_column int
```

### Column types

Type system is derived from Java language.


| Type Name   | Storage bits | Description                     |
| ----------: | -----------: | ------------------------------- |
| _byte_      | `8`          | signed integer  `-128` to `127` |
| _short_     | `16`         | signed integer  `-32768` to `32767` |
| _int_       | `32`         | signed integer  `0x80000000` to `0x7fffffff` |
| _long_      | `64`         | signed integer  `0x8000000000000000L` to `0x7fffffffffffffffL` |
| _float_     | `32`         | single precision IEEE 754 floating point value |
| _double_    | `64`         | double precision IEEE 754 floating point value |
| _date_      | `64`         | signed offset in milliseconds from [Unix Epoch](https://en.wikipedia.org/wiki/Unix_time) |
| _timestamp_ | `64`         | signed offset in microseconds from [Unix Epoch](https://en.wikipedia.org/wiki/Unix_time) |
| _string_    | `32+n*16`    | Length-prefixed sequence of UTF-16 encoded characters. Length is stored as signed 32-bit integer with maximum value of `0x7fffffff`|
| _binary_    | `64+n*8`     | Length-prefixed sequence of bytes. Length is stored as signed 64-bit integer with maximum value of `0x7fffffffffffffffL`|
| _symbol_    | `32`         | Symbols are stored as 32-bit signed indexes from symbol table. Each index will have a corresponding `string` value. Translation from index to string value is done automatically when data is being written or read. Symbol table is stored separately from column|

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

`capacity 16` advises storage engine about number of distinct values for this column. This advice affects choice of storage parameters, which in turn affects column read and writer performance. Under-allocating will cause performance degradation and over-allocating will increase disk space consumption.

`index` flag will result in storage engine maintaining _bitmap_ index of rows for every value of symbol. Having index will slightly decrease write performance of the column but it can increase performance of some read operations. SQL optimiser will make use of indexes automatically.

`index capacity 2048` advises storage engine about number of rows in index against each value of symbol.

### Add column

```sql
alter table <table_name> add column <column_name> <type> [, <column_name> <type>]
```

#### arguments
_table_name_ name of existing table. If table name contains spaces name should be in double quotes. Server will attempt to acquire writer for this operation. "table is busy" error is thrown when acquisition is unsuccessful.

_column_name_ is name of table column to be added. Column name is case sensitive and must be unique for table. "duplicate column" error is thrown when column name is non-unique.

_type_ is one of types described in table above.

#### remarks

Adding a single column is an atomic operation. Every precaution is taken to make column addition safe for existing table data. There is enough recovery information created beforehand to make sure system will auto-recover from hardware failures. When new column added successfully it will contain NULL values for the existing table rows. All existing read queries against affected table continue to run as normal.

Adding column is relatively light weight operation. It doesn't lock-out readers and produces minimal disk writes. Filling existing rows with NULL values is entirely virtual and result in no additional disk writes.

Adding multiple columns is non-atomic and it works until the first failure.. In that when second column add fails first column add might succeed.

#### example

```sql
alter table my_table add column my_column int
```

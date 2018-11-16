### Column types

Type system is derived from Java language.

#### byte

8-bit signed integer, `-128` to `127`

##### short

16-bit signed integer, `-32768` to `32767`

##### int

32-bit signed integer, `0x80000000` to `0x7fffffff`

##### long
64-bit signed integer, `0x8000000000000000L` to `0x7fffffffffffffffL`

##### float
32-bit single precision IEEE 754 floating point value.

##### double
64-bit double precision IEEE 754 floating point value

##### date
64-bit signed offset in milliseconds from Unix Epoch https://en.wikipedia.org/wiki/Unix_time

#### timestamp
64-bit signed offset in microseconds from Unix Epoch

##### string
Length-prefixed sequence of UTF-16 encoded characters. Length is stored as signed 32-bit integer with maximum value of `0x7fffffff`

#### binary
Length-prefixed sequence of bytes. Length is stored as signed 64-bit integer with maximum value of `0x7fffffffffffffffL`

#### symbol
Symbols are stored as 32-bit signed indexes from symbol table. Each index will have a corresponding `string` value. Translation from index to string value is done automatically when data is being written or read.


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

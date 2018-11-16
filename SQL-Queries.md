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

### binary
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
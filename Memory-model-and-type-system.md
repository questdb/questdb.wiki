### Memory model

QuestDB _cairo_ storage engine stores tables of data as files in a directory. Each table is stored in directory named after table. Each table column is stored as file in table directory, named after column. Optionally table can be partitioned on timestamp, by __DAY__, __MONTH__ or __YEAR__. In this case column files will be stored in sub-directories, named after specific time period.

Tables are appended to and data is never overwritten. Removing data is possible via either removing data partitions, which is in effect is removing directories on disk, or via copying subset of data into another table and dropping original table. To support "update" and "delete" use cases SQL is enhanced with dialect to identify versioned entities and query their history. _Delete_ is an append of new version with deleted flag. _Update_ is just an append of new version. The task is on SQL to sift through these updates in meaningful manner.

### Type system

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
| _symbol_    | `32`         | Symbols are stored as 32-bit signed indexes from symbol table. Each index will have a corresponding `string` value. Translation from index to string value is done automatically when data is being written or read. Symbol table is stored separately from column




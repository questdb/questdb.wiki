### Create table

```java
        CairoConfiguration configuration = new DefaultCairoConfiguration("/tmp/my_database");
        BindVariableService bindVariableService = new BindVariableService();
        try (Engine engine = new Engine(configuration)) {
            try (SqlCompiler compiler = new SqlCompiler(engine, configuration)) {
                compiler.compile(
                        "create table abc (" +
                                "a INT, " +
                                "b BYTE, " +
                                "c SHORT, " +
                                "d LONG, " +
                                "e FLOAT, " +
                                "f DOUBLE, " +
                                "g DATE, " +
                                "h BINARY, " +
                                "t TIMESTAMP, " +
                                "x SYMBOL, " +
                                "z STRING, " +
                                "y BOOLEAN" +
                                ") timestamp(t) partition by MONTH record hint 100", 
                        bindVariableService
                );
            }
        }

```

`configuration` holds various configuration settings that can be overridden via subclass. Most importantly configuration is bound to database _root_ - directory where table sub-directories will be created.

`engine` is a concurrent pool of table readers and writers.

`compiler` is the entry point for QuestDB SQL engine.


### Append

`TableWriter` facilitates table writes. To successfully create an instance of `TableWriter` table must already exist and has no other open writers against it. `TableWriter` constructor will attempt to obtain exclusive cross-process lock on the table.

##### Append example

```java
            try (TableWriter writer = engine.getWriter("abc")) {
                for (int i = 0; i < 10; i++) {
                    TableWriter.Row row = writer.newRow(Os.currentTimeMicros());
                    row.putInt(0, 123);
                    row.putByte(1, (byte) 1111);
                    row.putShort(2, (short) 222);
                    row.putLong(3, 333);
                    row.putFloat(4, 4.44f);
                    row.putDouble(5, 5.55);
                    row.putDate(6, System.currentTimeMillis());
                    // skip 7
                    // skip 8 - timestamp is already set via newRow() call
                    row.putSym(9, "xyz");
                    row.putStr(10, "abc");
                    row.putBool(11, true);
                    row.append();
                }
                writer.commit();
            }
```

Detailed steps are:

1. Create instance of `TableWriter`. In this case we use `engine` but we can also use `TableWriter` constructor directly.

```java
            try (TableWriter writer = engine.getWriter("abc")) {
```
`writer` instance must be eventually released to release resources. In this case it will be released back to engine for re-use. Constructing a new writer is a resource intensive operation and it will allocate memory on JVM heap. Writers lifecycle should be carefully considered for your particular use case.

2. Create a new row

```java
                    TableWriter.Row row = writer.newRow(Os.currentTimeMicros());
```

Although this operation semantically looks like a new object creation under the hood row instance is being re-used. Timestamp is necessary to determine partition for new row. Its value has to be either increment or stay the same as last row. When table is not partitioned and does not have designated timestamp column timestamp value can be `0`, e.g.

```java
                    TableWriter.Row row = writer.newRow(0);
```

3. Populate row columns

There are `put*` methods for every supported column type. Columns are updated by index for performance reasons:
```java
                    row.putLong(3, 333);
```
Column update order is not important and update can be sparse. All unset columns will default to NULL values.

4. Append row

It is a trivial and lightweight method call

```java
                    row.append();
```
Appended rows are not visible to readers until they are committed. Unneeded row can also be cancelled if required.

```java
                    row.cancel();
```
Pending row is automatically cancelled when `writer.newRow()` is called.

5. Commit changes

Commit makes changes visible to readers. This method call is atomic and has complexity of O(1).

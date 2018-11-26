### Create table programmatically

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
                                "t DATE, " +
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


### Programmatic write

`TableWriter` facilitates table writes. To successfully create an instance of `TableWriter` table must already exist and has no other open writers against it. `TableWriter` constructor will attempt to obtain exclusive cross-process lock on the table.




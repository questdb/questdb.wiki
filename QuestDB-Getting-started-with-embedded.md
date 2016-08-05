# Getting started with QuestDB embedded

Maven dependency

```xml
<dependency>
    <groupId>org.questdb</groupId>
    <artifactId>questdb-core</artifactId>
    <version>3.0.0-SNAPSHOT</version>
</dependency>
```

Create `JournalFactory` and link it to directory on disk. This directory must exist and can be empty to start with or can contain existing journals.

```java
JournalFactory factory = new JournalFactory("/opt/data/questdb");
```
JournalFactory is not thread-safe and it's usual lifecycle is single instance per thread. Multi-threaded access is implemented elsewhere.

Next up, create an instance of `JournalWriter` and journal "customers" on disk.

```java
JournalWriter writer = factory.writer(
                new JournalStructure("customers").
                        $int("id").
                        $str("name").
                        $ts("updateDate").
                        $()
)
```
Above `JournalStructure` defines structure of new journal. If "customers" already exists you can simply use
```java
JournalWriter writer = factory.writer("customers");
```
Lets write some data
```java
Rnd rnd = new Rnd();

int updateDateIndex = writer.getMetadata().getColumnIndex("updateDate");

long timestamp = System.currentTimeMillis();
for (int i = 0; i < 1000000; i++) {
   JournalEntryWriter ew = writer.entryWriter();

   // columns accessed by index
   ew.putInt(0, rnd.nextPositiveInt());
   ew.putStr(1, rnd.nextChars(25));

   // you can use column index we looked up earlier
   ew.putDate(updateDateIndex, timestamp);

   // increment timestamp by 30 seconds
   timestamp += 30000;

   // append record to journal
   ew.append();
}
// commit all records at once
// there is no limit on how many records can be in the same transaction
writer.commit();
```
Now we can execute a query
```java
QueryCompiler compiler = new QueryCompiler();

try (RecordSource rs = compiler.compile(factory, "customers")) {
    RecordCursor cursor = rs.prepareCursor(factory);
    int count = 0;
    while (cursor.hasNext()) {
        Record r = cursor.next();

        r.getInt(0);
        r.getFlyweightStr(1);
        r.getDate(2);

        count++;
    }
}
```
QuestDB here uses shorthand `customers` instead of `select * from customers`. You can try other queries, such as
```sql
select name from customers
```
or to match name with regex
```sql
customers where name ~ 'X'
```
and so on.

[Source code of full example](https://github.com/bluestreak01/questdb/blob/master/examples/src/main/java/org/questdb/examples/query/GenericAppend.java)
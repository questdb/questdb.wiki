In simplest of cases it is possible to get doing without a DDL of sorts. Just create a factory and throw POJO at a journal:

```java
JournalFactory factory = new JournalFactory("/some/location");
JournalWriter<MyClass> writer = factory.writer(MyClass.class);

writer.append(new MyClass());
writer.commit();
```

Most of the time however there is one or many reasons where you may _want_ to define a schema.

### Partitioning

Build just enough configuration to partition your data on timestamp column:

```java
JournalFactory factory = new JournalFactory(
    new JournalConfigurationBuilder() {{
       $(MyClass.class).partitionBy(PartitionType.MONTH);
    }}
    .build("/some/location"));
```

And have data stored in sub-directories under journal dir. Sub-directory names depend on partition type:

* Year - YYYY
* Month - YYYY-MM
* Day - YYYY-MM-DD

which would make data in our example to be stored in /some/location/MyClass/YYYY-MM. 

Partition directories are self sufficient and can be moved around disk using your favorite file management tool, however Journal instances must be closed before doing so. This is because Journal may keep a transient reference on partition directory, which would cause an error if partition that is missing is accessed.


### Symbols

Another time you want explicit configuration if some of Strings are heavily repeated. An example of repeated string values is tick data on a stock symbol where same stock symbol can change price several times per second.

When you declare column a _symbol_ NFSdb will [intern](http://en.wikipedia.org/wiki/String_interning) string values storing only an integer against reliant records records. Doing this can yeild siginficant space/time savings.

```java
JournalFactory factory = new JournalFactory(
    new JournalConfigurationBuilder() {{
        $(MyClass.class).$sym("name");
    }}
    .build("/some/location"));
```

To participate in queries symbols can be indexed. As with any database indexes will have impact on speed of append operations, but as luck would have it NFSdb index append is fast, so performance impact is not huge.

```java
JournalFactory factory = new JournalFactory(
    new JournalConfigurationBuilder() {{
        $(MyClass.class).$sym("name").index().valueCountHint(100);
    }}
    .build("/some/location"));
```

`valueCountHint` is optional here and it has no functional impact. That being said good guesses are rewarded with great performance.

### Storage size

NFSdb maps journal pages into system memory via memory mapped files. It is important to select correct buffer size so that IO operations are not too granular. To help NFSdb work out buffer size there is _record_count_hint_ that can be specified for journal, which is an estimated number of records in journal or partition, if journal is partitioned. Value of this parameter will be used to calculate buffer sizes for individual columns and is usually rounded to nearest power of two.

If the value of _record_count_hint_ is set too low NFSdb could end up using CPU time to manage large number of small buffers, which will cause both read and write performance to drop. 

Specifying larger _record_count_hint_ will overallocate disk space, which isn't a big problem on OS that support sparse files. There actual disk utilisation by journal is determined by how much data is physically written to it.

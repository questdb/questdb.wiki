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

Another time you want explicit configuration if some of String are heavily repeated. Good example of repeated string is tick data on a stock symbol. Net result is a lot of records with same string value.

When you declare such string a _symbol_ NFSdb will [intern](http://en.wikipedia.org/wiki/String_interning) them storing only integer value against records. Doing this can yeild siginficant space/time savings.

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

`valueCountHint` is optional here and it has no functional impact. That being said good guesses are rewarded with great performance and bad guesses are penalised. You don't have to be accurate here, it is better to over-estimate than under-estimate.
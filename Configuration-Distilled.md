## Getting started with NFSdb 2.0

I wont patronise you with details of adding Maven dependency and cut straight to the chase by showing your how to write and read data.

Everything beings with _JournalFactory_. In its simplest form JournalFactory takes one parameter, which is path on disk where data is going to be written to. For example:

```java
JournalFactory factory = new JournalFactory("/path")
```

Next step, is to have _JournalWriter_, an instance of which would be strongly coupled with a data model Class:
```java
JournalWriter<Price> writer = factory.writer(Price.class);
```
_Price_ is a POJO, which would be part of your data model. This class is not under any contract.

And the last step is to use writer to do the writing:
```java
writer.append(new Price());
// more appends
writer.commit();
```

Full version of this code may look something like:

```java
public class SimplestAppend {
    /**
     * Appends 1 million rows.
     *
     * @param args factory directory
     * @throws com.nfsdb.journal.exceptions.JournalException
     */
    public static void main(String[] args) throws JournalException {
        try (JournalFactory factory = new JournalFactory("/path")) {
            final int count = 1000000;

            try (JournalWriter<Price> writer = factory.writer(Price.class)) {
                long tZero = System.currentTimeMillis();
                Price p = new Price();
                for (int i = 0; i < count; i++) {
                    p.setTimestamp(System.currentTimeMillis());
                    p.setSym(String.valueOf(i % 20));
                    p.setPrice(i * 1.04598 + i);
                    writer.append(p);
                }

                // commit is necessary
                writer.commit();
                System.out.println("Persisted " + count + " objects in " +
                        TimeUnit.NANOSECONDS.toMillis(System.nanoTime() - tZero) + "ms.");
            }
        }
    }
}
```


An eagle-eyed reader may notice that this is an article about configuration and so far there wasn't any configuration! And they would be right!

Above example would create unpartitioned, unindexed journal. When you examine "/path/com.myco.Price" directory, you would observe that Writer stored your instances in a file-per-attribute format with file names after names of Price attributes.

## Partitioning

If you would like to partition your data we would need to add some configuration. So lets get started:

```java
        JournalFactory factory = new JournalFactory(
                new JournalConfigurationBuilder() {{
                    $(Price.class)
                            .partitionBy(PartitionType.DAY)
                            .$ts("timestamp")
                    ;
                }}.build("/path")
```

JournalConfigurationBuilder() is to the rescue to create an instance of "/path" bound JournalConfiguration.

```java
$ts("timestamp")
```
tells configuration that your class Price has timestamp data
```java
partitionBy(PartitionType.DAY)
```
tells to partition your price by each DAY in this timestamp. In fact NFSdb can only physically partition timestamp column and none others. Each DAY of data would be written to separate directory, named after the date (2014-08-01, 2014-08-02 etc)
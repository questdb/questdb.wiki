Configuration has always been an Achilles heel of NFSdb, somewhat difficult to understand, may be cumbersome and ultimately a noticeable hindrance to getting started. We at NFSdb care as much about APIs as we do about performance so we had to address this sticky point.

# Getting started with NFSdb 2.0

I wont patronise you with details of adding Maven dependency and cut straight to the chase.

Create an instance of JournalFactory:

```java
JournalFactory factory = new JournalFactory("/path")
```

"/path" can be an empty directory to start with.

Next have a Java object you'd like to write to disk, can be any POJO, really pick any.

Next, create a writer instance:

```java
JournalWriter<Price> writer = factory.writer(Price.class);
```

Next, write your POJO instance:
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
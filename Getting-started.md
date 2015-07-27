I wont patronise you with details of adding Maven dependency and cut straight to the chase by showing your how to write and read data.

Everything begins with _JournalFactory_. In its simplest form JournalFactory takes one parameter, which is path on disk where data is going to be written to. For example:

```java
JournalFactory factory = new JournalFactory("/path")
```
## Writing

For writing  we need to have _JournalWriter_, an instance of which would be strongly coupled with a data model Class:
```java
JournalWriter<Price> writer = factory.writer(Price.class);
```
_Price_ is a POJO, which would be part of your data model. This class is not under any contract.

And this is how you can do the writing:
```java
writer.append(new Price());
// more appends
writer.commit();
```

Writer instances are not thread safe. In multithreaded environment you have these options:
- have an exclusive lock on writer instance so that only one thread can use instance at a time
- have each thread use its own instance of writer, each of which would be writing to _different_ disk locations. Writing to the same disk location by multiple threads or processors is not possible.

For your convenience, here is a fully functional code for writing:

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
                System.out.println(
                    "Persisted " 
                    + count 
                    + " objects in " 
                    + TimeUnit.NANOSECONDS.toMillis(
                          System.nanoTime() - tZero
                      ) 
                    + "ms.");
            }
        }
    }
}
```

## Reading

To read data we can reuse JournalFactory instance by creating a reader:
```java
Journal<Price> reader = factory.reader(Price.class);
```

_Journal_ instances are iterable and they can be used by "for" loop quite easily:

```java
for(Price p: reader) {
   System.out.println(p);
}
```

Journal instances are also not thread-safe. However, multiple journals can read same disk location concurrently.  In addition Journal can consistently read data that is being written. So there is no need to synchronise concurrent writer and readers. 

This is fully functional reader example for your convenience:

```java
public class SimplestIterate {
    public static void main(String[] args) throws JournalException {
        try (JournalFactory factory = new JournalFactory(args[0])) {

            try (Journal<Price> journal = factory.reader(Price.class)) {
                long tZero = System.nanoTime();
                int count = 0;

                for (Price p : journal) {
                    assert p != null;
                    count++;
                }

                System.out.println("Read " + count + " objects in " +
                        TimeUnit.NANOSECONDS.toMillis(System.nanoTime() - tZero) + "ms.");
            }
        }
    }
}
```
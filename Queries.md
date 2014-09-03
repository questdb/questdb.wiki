## Contents

<a name="top"></a>
- [Query by interval](#query-by-interval)
- [Query by symbol](#query-by-symbol)

## Query by interval

Before quering by interval the data must have a nominated timestamp column. Type of timestamp column must be _long_ and unit of measure _millisecond_ :

```java
public class Quote {
    // this is good timestamp candidate
    private long timestamp;
    private String sym;
    private double bid;
    private double ask;
    private int bidSize;
    private int askSize;
    private String mode;
    private String ex;
};
```

Make _JournalFactory_ aware the timestamp:

```java
JournalFactory factory = new JournalFactory(
    new JournalConfigurationBuilder() {{
            $(Quote.class).$ts("timestamp");
    }}.build(journalLocation)
);
```

If your timestamp field has name "timestamp" you can use shorter version:

```java
JournalFactory factory = new JournalFactory(
    new JournalConfigurationBuilder() {{
            $(Quote.class).$ts();
    }}.build(journalLocation)
);
```

After this is setup, read data by iterating over an interval using this semantic:

```java

Journal<Quote> journal = factory.reader(Quote.class);

DateTime lo = Dates.utc().minusDays(30);
DateTime hi = lo.minusDays(10);

// iterate the interval between lo and hi millis.
for (Quote q : journal.query().all().iterator(Dates.interval(lo, hi))) {
    assert q != null;
}
```

Jump to [fully working example] (https://github.com/NFSdb/nfsdb/blob/master/nfsdb-examples/src/main/java/org/nfsdb/examples/iterate/IntervalExample.java)

[To top](#top)

## Query by symbol

This section assumes that you know what [symbol]() is. 
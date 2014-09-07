## Overview

Most of NFSdb classes, most notably `Journal` and `JournalWriter`, are _single-threaded_. This does mean that only one thread can write journal at a time. To achieve concurrent writes application must either:

- use a lock to ensure single threaded access to journal writer
- use a queue or disruptor ring buffer to publish objects and a separate thread to consume the queue and write objects out
- write objects out to separate journals and have background thread merge them into consolidated store. NFSdb has a toolset to make this task easier.

Reader concurrency is more attainable. While `Journal` instances are still single threaded affair it is possible to read same journal by having multiple readers for the same location. For example:

```java
Journal<Price> reader1 = factory.reader(Price.class);
Journal<Price> reader2 = factory.reader(Price.class);
```

`reader1` and `reader2` can be accessed simultaniously.

It is also possible to pool readers using `JournalPool` that can be created as follows:

```java
JournalPool pool = new JournalPool(
    new JournalConfigurationBuilder().build("/path")
    , 10
);
```

`pool` instance is thread-safe and can be used like this by each thread:

```java
try (JournalReaderFactory rf = pool.get()) {
    try (Journal<Quote> r = rf.reader(Quote.class)) {
        r.query().all().asResultSet().read();
    }
} catch (InterruptedException | JournalException e) {
    exceptions.add(e);
    break;
}
```

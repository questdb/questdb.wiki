As you probably know there is more than one way to skin a cat. In case of NFSdb, the simplest is to read data is to iterate a journal:

```java
Journal<Quote> journal = factory.reader(Quote.class);
for (Quote q : journal) {
    assert q != null;
    count++;
}
```
If your journal is too-big one problem you may have is creating a lot of garbage in loop. To help with that problem there is _buffered_ iterator:

```java
for (Quote q : journal.bufferedIterator()) {
    assert q != null;
    count++;
}
```
This iterator reuses same instance of Quote, so be aware that you have to deep-copy *q* if you need to hold on to it.

In cases there loop body takes significant time there could be a place for a concurrent producer-consumer interaction, where Journal is the producer and loop body is the consumer. ConcurrentIterator is there to help with this scenario:
```java
try (ConcurrentIterator<Quote> iterator 
                  = journal.concurrentIterator().buffer(1024 * 64)) {
    for (Quote q : iterator) {
        assert q != null;
        count++;
    }
}
```

_ConcurrentIterator_ starts on background thread and feeds data via a buffer() and due to that Thread ConcurrentIterator must be closed after loop exits. Starting up, tearing down and handing data over to thread is not free. Please always test if ConcurrentIterator suits your task better than any other.
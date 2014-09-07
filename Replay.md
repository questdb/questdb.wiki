Replay is useful for back-testing and subjecting your system to pre-determined data stream with real-life time distribution qualities.

The following example assumes that you have a `Journal` of time series data.

```java
JournalFactory factory = new JournalFactory("/path");
Journal<Quote> reader = factory.reader(Quote.class);

ReplayIterator<Quote> replay = new ReplayIterator<>(
        reader
        , MilliClock.INSTANCE
        , 1f
        ,
        new TimeSource<Quote>() {
            @Override
            public long getTicks(Quote object) {
                return object.getTimestamp();
            }
        });

for (Quote q : replay) {
    //
}
```

- `reader` in this case is entire `Journal`. It can however be any collection or any `Journal` iterator - `iterator()`, `bufferedIterator()`, `concurrentIterator()`, `increment()`, `incrementBuffered()`
- `1f` is replay speed multiplier.
- `Clock` is a mechanism to provide unit of measure for time. There are two implementations `MilliClock` and `NanoClock` or you can write your own.
- `TimeSource` sources `long` timestamp from iterator objects. The unit of measure of timestamps must match the unit of measure of the `Clock`

Replay iterator `next()` method will be pausing according to time intervals between elements in the source `Journal`. The pause is in fact busy-wait to achieve precision. Test rig should take this into account by having an available CPU core.
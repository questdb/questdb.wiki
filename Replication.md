## Overview

NFSdb can maintain hot copies of journals over network. These copies are immediately available for read operations without any failover steps required.

This is a schematic representation of NFSdb replication topology:

![NFSdb replication topology](http://github.nfsdb.org/wiki/images/replication.png)

## JournalWriter

Writer instances are created as usual, they are unaware that replication is taking place. Application code that interacts with these writers also replication-unaware.

## JournalServer

Server component with default configuration can be created as follows:

```java
JournalServer server = new JournalServer(factory);
server.publish(writer1);
server.publish(writer2);
server.publish(writerN);
server.start();
```

This starts a TCP listener on port 7075 on all network interfaces as well as multicast listener on 230.100.12.1:4446. Multicast allows `JournalClient` instances find out server IP address automatically.

`JournalServer` can be customised by supplying `ServerConfig` instance:

```java
JournalServer server = new JournalServer(
        new ServerConfig() {{
            // you can bind server to specific NIC, if your hardware has
            // multiple network cards
            setHostname("localhost");
            // or
            //setIfName("lo");
            setPort(7075);
            setMulticastAddress("230.100.12.1");
            setMulticastPort(4446);
        }}
        , factory);
```

`JournalServer` publishes its writers serially. This works for journals that are updated at low rate, such as reference data. If you want to replicate time series with high volume of updates you may want to consider creating multiple instances of `JournalServer`. Naturally these instances must be listening on different ports and possibly even NICs.

It is worth knowing that if you have sufficiently high volue of data a single instance of `JournalServer` can saturate your network interface. We have seen `JournalServer` replicating at over 300MB/s on loopback interface. So it is not always worth to have multiple servers on same NIC.

## JournalClient

Simple `JournalClient` can be created as follows:

```java
final JournalClient client = new JournalClient(factory);
client.subscribe(Price.class, null, "price-copy");
client.subscribe(Quote.class, null, "quote-copy");
client.start();
```

In this example `JournalClient` _discovers_ server instance using default multicast address and port. As it is the case with `JournalServer`, `JournalClient` can also be customised with `ClientConfig` instance:

```java
final JournalClient client = new JournalClient(
        new ClientConfig() {{
            setHostname("localhost");
            setPort(7075);
            // Nagle's algorithm on/off
            // see (http://en.wikipedia.org/wiki/Nagle's_algorithm)
            setTcpNoDelay(true);
        }}
        , factory
);
```

As you can tell both `JournalServer` and `JournalClient` can be configured manually, in case multicast does not work on your network or manual configuration is more appropriate.

`JournalClient` can subscribe to _any_ of journals published by `JournalServer`. It does not have to subscribe to _all_ journals. Subscriptions must match with published journals, for example for  `JournalServer` publishing these journals:

```java
JournalWriter<Price> w1 = factory.writer(Price.class);
JournalWriter<Price> w2 = factory.writer(Price.class, "hotspot-price");
server.publish(w1);
server.publish(w2);
```

subscription semantics would be as follows:
```java
// null here matches default location of writer1 and 
// "price-copy" is location local to client
client.subscribe(Price.class, null, "price-copy");
// "hotspot-price" location matches that of writer2
client.subscribe(Price.class, "hotspot-price", "hotspot-price-copy");
```

## Incremental replication

To achieve good performance `JournalClient` consumes data incrementally as a difference between its current state and state of server copy. This makes it possible for client to go offline while server is publishing and upon next start automatically download the diff.

To download fresh server copy you can delete local copy and restart client.

## Reading data on client

To read data produced by `JournalClient` it is enough to open readers on appropriate locations. Following previous example you can open readers:

```java
Journal<Price> r1 = factory.reader(Price.class, "price-copy");
Journal<Price> r2 = factory.reader(Price.class, "hotspot-price-copy");
```

Reader would take (zero-copy) snapshot of underlying journal, view of which can be updated in one of following ways:

- open a new reader; this is by far the slowest way of updating snapshot
- `Journal.refresh()`, which returns `true` if journal snapshot has been updated and `false` is there are no updates. Once `refresh()` returns `true` application can start querying for new data right away.
- `Journal.increment()`, which returns iterator over data increment only. If there was no updates the iterator will be empty.

## Example

There is a working [replication example](https://github.com/NFSdb/nfsdb/tree/master/nfsdb-examples/src/main/java/org/nfsdb/examples/network/plain) in our repository, check it out.
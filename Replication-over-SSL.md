## Overview

Both `JournalServer` and `JournalClient` for better or worse support SSL. Their SSL implementation is based on standard Java SSL stack, so if you know how that is configured for other applications configuring NFSdb would be piece of cake.

Personally I find Java SSL stack overly complicated so I tried to save some of the pain for NFSdb users with simplified configuration options.

## JournalServer SSL

To kick things off lets see how we can configure a server to accept SSL connections:

```java
JournalServer server = new JournalServer(
        new ServerConfig() {{
            getSslConfig().setSecure(true);
            try (InputStream is = this.getClass().getResourceAsStream("/keystore/singlekey.ks")) {
                getSslConfig().setKeyStore(is, "changeit");
            }
        }}
        , factory);
```

Here we tell server two things:

- network traffic has to go via secure channel
- supply keystore to be used

Creating keystore file is a well publicised subject, so I encourage you to google for it and choose your own poison.

The above configuration works fine provided your keystore type is "JKS" and password is the same as password of all Certs. For more complex keystores you can use extended semantic of `setKeyStore()` call:

```java
public void setKeyStore(
   String type
   , InputStream stream
   , String password
   , String alias
   , String aliasPassword
);
```
This should cover variety of keystores out there.

## JournalClient SSL

`JournalClient` configuration should be simpler:

```java
final JournalClient client = new JournalClient(
      new ClientConfig() {{
          getSslConfig().setSecure(true);
      }}
      , factory
);
```

This will work if your server uses Cert is issued by an authorized certificate authority. For self-signed Certs you have two options:

- accept _any_ cert
- provide trust store, which contains public part of server cert

Accepting any cert is not very secure, but it very useful to simplify some processes. This is how it is done:

```java
final JournalClient client = new JournalClient(
      new ClientConfig() {{
          getSslConfig().setSecure(true);
          getSslConfig().setTrustAll(true);
      }}
      , factory
);
```

Providing trust store is relatively easy too, excluding effort require to generate trust store file:
```java
final JournalClient client = new JournalClient(
        new ClientConfig() {{
            getSslConfig().setSecure(true);
            try (InputStream is = this.getClass().getResourceAsStream("/keystore/singlekey.ks")) {
                getSslConfig().setTrustStore(is, "changeit");
            }
        }}
        , factory
);
```

This is `setTrustStore()` semantics for more complicated trust store files:
```java
public void setTrustStore(
   String type
   , InputStream stream
   , String password
   , String alias
);
```

## Client authentication

If client authentication is enabled `JournalClient` is required to present a certificate that `JournalServer` can recognised. Certificate exchange is done during initial SSL handshake and if `JournalClient` does not have valid Cert connection is refused.

Client authentication is switched on on server:

```java
JournalServer server = new JournalServer(new ServerConfig() {{
    getSslConfig().setSecure(true);
    getSslConfig().setRequireClientAuth(true);
    // server keys
    try (InputStream is = this.getClass().getResourceAsStream("/keystore/singlekey.ks")) {
        getSslConfig().setKeyStore(is, "changeit");
    }
    // client keys
    try (InputStream is = this.getClass().getResourceAsStream("/keystore/singlekey.ks")) {
        getSslConfig().setTrustStore(is, "changeit");
    }
}}, factory);
```

`JournalServer` must be supplied trust store, that contains Certs of clients that are allowed connection.

`JournalClient` is challenged for client Cert by server automatically. In order to enable client authenticate successfully, a keystore must be provided via `ClientConfig`:

```java
JournalClient client = new JournalClient(new ClientConfig() {{
    getSslConfig().setSecure(true);

    // key used for client authentication
    try (InputStream is = this.getClass().getResourceAsStream("/keystore/singlekey.ks")) {
        getSslConfig().setKeyStore(is, "changeit");
    }

    // server public key in case of self-signed certs 
    // or comment this out if your server Cert is issued by well-known authority.
    try (InputStream is = this.getClass().getResourceAsStream("/keystore/singlekey.ks")) {
        getSslConfig().setTrustStore(is, "changeit");
    }
}}, factory);
```

## Performance confideration

Traffic encryption has a performance penalty in terms of CPU usage and network traffic increase. In our tests we found SSL to be about 10 times slower compared to unencrypted replication, peaking at about 30MB/s. 

## SSL example

We have a fully working example of [replication over SSL] (https://github.com/NFSdb/nfsdb/tree/master/nfsdb-examples/src/main/java/org/nfsdb/examples/network/ssl) in our git repository.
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
void setKeyStore(String type, InputStream stream, String password, String alias, String aliasPassword);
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
```
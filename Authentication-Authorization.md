
Types of authentication supported by NFSdb are:

* Client Certificate authentication
* Shared secret authentication
* Kerberos authentication


## Client Certificate authentication

Certificate auth is done during SSL handshake. Configure your JournalServer to request client Cert:

```java
JournalServer server = new JournalServer(new ServerConfig() {{
    getSslConfig().setSecure(true);

    // request client to send its Certificate
    getSslConfig().setRequireClientAuth(true);

    // server keys
    try (InputStream is = this.getClass().getResourceAsStream("/keystore/keystore.ks")) {
        getSslConfig().setKeyStore(is, "changeit");
    }
    // client keys
    try (InputStream is = this.getClass().getResourceAsStream("/keystore/truststore.ks")) {
        getSslConfig().setTrustStore(is, "changeit");
    }
}}, factory);
```

Make sure that `trusstore.ks` contains key that `JournalClient` is sending.

Client configuration needs to include keystore:

```java
JournalClient client = new JournalClient(new ClientConfig() {{
    getSslConfig().setSecure(true);

    // key used for client authentication
    try (InputStream is = this.getClass().getResourceAsStream("/keystore/keystore.ks")) {
        getSslConfig().setKeyStore(is, "changeit");
    }

    // server public key in case of self-signed certs 
    // or comment this out if your server Cert is issued by well-known authority.
    try (InputStream is = this.getClass().getResourceAsStream("/keystore/trusstore.ks")) {
        getSslConfig().setTrustStore(is, "changeit");
    }
}}, factory);
```

Client and Server KeyStores and TrustStores have to be configured to support authentication procedure:

* JournalServer challenges JournalClient for Cert
* JournalClient sends Cert from its KeyStore
* JournalServer validates Cert via its TrustStore

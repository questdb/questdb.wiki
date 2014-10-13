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

Client and Server KeyStores and TrustStores have to be configured to support this authentication procedure:

* JournalServer challenges JournalClient for Cert
* JournalClient sends Cert from its KeyStore
* JournalServer validates Cert via its TrustStore

## Shared secret authentication

Shared secret is a piece of data known only to client and server. This can be username/password, passphrase or array of bytes.

Validation of shared secret on server is done via `Authorizer`:

```java
JournalFactory factory = new JournalFactory(location);
JournalServer server = new JournalServer(factory, new Authorizer() {
    @Override
    public boolean isAuthorized(byte[] token, List<JournalKey> requestedKeys) throws Exception {
        return "MY SECRET".equals(new String(token, "UTF8"));
    }
});
```

and via `CredentialProvider` on client:

```java
JournalFactory factory = new JournalFactory(args[0]);
final JournalClient client = new JournalClient(factory, new CredentialProvider() {
    @Override
    public byte[] createToken() throws Exception {
        return "MY SECRET".getBytes("UTF8");
    }
});
```
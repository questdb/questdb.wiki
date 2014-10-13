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

## Kerberos authentication

Kerberos authentication is in reality a shared key auth, where `kerberos token` or otherwise known as `service token` is the shared key.

To enable kerberos auth on server you can use `KrbAuthenticator`, which job it is to translate `service token` to `username` your application can actually use.

```java
JournalFactory factory = new JournalFactory(location);
JournalServer server = new JournalServer(
    factory
    , new KrbAuthenticator(
        "/path/to/krb5.conf"
        , "principal"
        , "/path/to/keytab"
        , "HOST/service"
        , new KrbAuthorizer() {
            boolean isAuthorized(String principal, List<JournalKey> requestedKeys) throws Exception {
                return "johndoe".equals(principal);
            }
        }
    )
);
```

`/path/to/krb5.conf` - configuration file describing location of your KDC (Kerberos Domain Controller, which is your Active Directory server in most cases). There are plenty of examples of this file on the internet.

`principal` - is username that is used to validate `service tokens`. Typically this is a dedicated Windows account used by your server.

`/path/to/keytab` - this is encrypted "password" for the `principal` above.

`HOST/service` - is the service name, otherwise known as SPN token that is associated with your server AND `principal`. The association has to be done on KDC, which on Windows is running `setspn -A HOST/service principal` as domain administrator.

`KrbAuthorizer` - does authentication/authorization on username, which is derived from `service token` by KrbAuthenticator. If token is invalid, `KrbAuthorizer` will not be called and client authentication will fail automatically.

To support Kerberos authentication on client you can employ either `KrbCredentialProvider` or `SSOCredentialProvider`. The former generates `service token` for fixed user and the latter for currently logged in user, which works only on Windows.

`KrbCredentialProvider` example:

```java
JournalFactory factory = new JournalFactory(args[0]);
final JournalClient client = new JournalClient(
    factory
    , new KrbCredentialProvider(
        "/path/to/krb5.conf"
        , "principal"
        , "/path/to/keytab"
        , "HOST/service"
    )
);
```

`/path/to/krb5.conf` - same as for server, coordinates of KDC
`principal` - is the username client authenticates with `JournalServer`
`/path/to/keytab` - encrypted password for `principal`
`HOST/service` - service has to to match that of `JournalServer`. Client `principal` doesn't have to be associated with `service name` like server principal does.

`SSOCredentialProvider` example:

```java
JournalFactory factory = new JournalFactory(args[0]);
final JournalClient client = new JournalClient(
    factory
    , new SSOCredentialProvider("HOST/service")
);
```

Because `SSOCredentialProvider` relies heavily on Windows to have authenticated current user, the only argument it needs is `service name`, which must match that of `JournalServer`
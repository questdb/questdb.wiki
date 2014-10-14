
## Auto-reconnect configuration

`JournalClient` maintains constant heartbeat with `JournalServer`, which makes is possible to have `JournalClient` to reconnect automatically in case connection to server is lost for any reason. Reconnects are disabled by default, which means `JournalClient` will shut down in case of error.

To leverage reconnect behaviour application can use `ReconnectPolicy`
```java
JournalClient client = new JournalClient(
    new ClientConfig() {{
        getReconnectPolicy().setLoginRetryCount(3);
        getReconnectPolicy().setRetryCount(5);
        getReconnectPolicy().setSleepBetweenRetriesMillis(TimeUnit.SECONDS.toMillis(1));
    }}
    , factory
);
```

Policy differentiate between network issues and login failures, you can adjust values in a way that client does not lock-out user account in case of configuration issues.

Note, reconnect policy is only in force when already connected client experiences faults. If client is unable to connect when it is being started for the first time it will throw exception into application code and will not attempt to reconnect.

If client-server connection is interrupted during data transfer, client will roll back current transaction and re-request correct data segment from server to ensure database consistency.
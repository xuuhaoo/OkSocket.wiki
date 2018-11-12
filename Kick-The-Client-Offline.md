* You should find the client which you want to kick offline and as following code.

```java
     IClientPool pool = mServerManager.getClientPool();
     IClient client = pool.findByUniqueTag(/* the client name's you want to kick offline */);
     //you can call disconnect with exception.
     client.disconnect(new Exception("exception msg"));
     //or you just disconnect it.
     client.disconnect();
```

## That's Done !
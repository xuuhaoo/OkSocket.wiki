* Every client has a name. By default, the name is IP Address he has.
```java
    //When the client is connected in the first time.
     @Override
     public void onClientConnected(IClient client, int serverPort, IClientPool clientPool) {
           //the name must unique in this client pool.you'd better check it first.
           if(clientPool.findByUniqueTag(/* name for this client */) == null){
                client.setUniqueTag(/* name for this client */);
           }
     }
```

###  What the name to do for?
- 1.you can find it in client pool by name AKA `unique tag`.
- 2.you can cache the name for your business logic.

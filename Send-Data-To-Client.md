* Send To All
```java
    mServerManager.listen();
    IClientPool pool = mServerManager.getClientPool();
    pool.sendToAll(/* Which will be send */);
```
> Anyway you can keep the `ClientPool` 

* Send To Some One
```java
    mServerManager.listen();
    IClientPool pool = mServerManager.getClientPool();
    //The tag you have set.If you never set the tag, the IP address will be the default tag
    IClient client = pool.findByUniqueTag("192.168.1.1");
    pool.send(/* Which will be send */);
```
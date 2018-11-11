
* If you need to use the SocketServer feature, you need to integrate Server-Plugin. According to the integration documentation. [Integration WIKI](https://github.com/xuuhaoo/OkSocket/wiki/Integration)

### First Get Register
```java
//You should prepare a unused port, and get `IRegister` first
IRegister register = OkSocket.server(/*port*/);
```
### Through Register To Get Manager
```java
IServerManager serverManager = register.registerReceiver(new ServerActionAdapter() {
            @Override
            public void onServerListening(int serverPort) {
                
            }

            @Override
            public void onServerWillBeShutdown(int serverPort, IServerShutdown shutdown, IClientPool clientPool, Throwable throwable) {
               
            }

            @Override
            public void onServerAlreadyShutdown(int serverPort) {
               
            }
        });
```
### Then Start Listen
```java
 if (!serverManager.isLive()) {
     serverManager.listen();
 }
```
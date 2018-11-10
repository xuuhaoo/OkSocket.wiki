### Normal Disconnection
```java
ConnectionInfo info = new ConnectionInfo("104.238.184.237", 8080);
IConnectionManager manager = OkSocket.open(info);
manager.disconnect();
```
### Custom Exception In Disconnecting
```java
ConnectionInfo info = new ConnectionInfo("104.238.184.237", 8080);
IConnectionManager manager = OkSocket.open(info);
manager.disconnect(new CustomException("custom exception"));
```
```java
     mServerManager = OkSocket.server(/* the port you need listened */).registerReceiver(new ServerActionAdapter() {
            @Override
            public void onClientConnected(IClient client, int serverPort, IClientPool clientPool) {
                //You need add a callback when client connected.
                //All IO things will through by this callback.
                client.addIOCallback(DemoActivity.this);
            }

            @Override
            public void onClientDisconnected(IClient client, int serverPort, IClientPool clientPool) {
                //You need remove the callback when client is disconnected.
                client.removeIOCallback(DemoActivity.this);
            }

        });

```
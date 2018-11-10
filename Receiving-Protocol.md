* The OkSocket receiving data need a specific format, and the library provides the interface for modifying the reading protocol. See below for the default reading protocol we provided.
![img](https://github.com/xuuhaoo/OkSocket/blob/master/payload_explain.png?raw=true)
* As above, the headers is 4 bytes of type int, the int value identifies the inclusions the length of the payload, this is the default setting, if you want to custom package header please according to the following method.

#### For Client
```java
//Set the custom parsing protocol
OkSocketOptions.Builder okOptionsBuilder = new OkSocketOptions.Builder();
okOptionsBuilder.setReaderProtocol(new IReaderProtocol() {
    @Override
    public int getHeaderLength() {
    	/* 
         * Returns a custom header length that can't be zero or a negative number.
         * The value which you returned should be according 
         * to the fixed length of the header in the server document
         */
        return /*fixed header length*/;
    }

    @Override
    public int getBodyLength(byte[] header, ByteOrder byteOrder) {
        /*
         * Body length is also called Payload length, 
         * This value should be read from the header which is function's input parameters.
    	 * When you parsing the payload length from header, you'd better pay attention to the byteOrder in parameters.
         * We strongly recommend you use java.nio.ByteBuffer to do that. And you need return the payload 
         * length except fixed header length
         */
        return /*payload length except fixed header length*/;
    }
});
//Set the modified parameter to the connection manager
mManager.option(okOptionsBuilder.build());


//...After the parsing header is properly set...
@Override
public void onSocketReadResponse(Context context, ConnectionInfo info, String action, OriginalData data) {
    //Follow the above rules, this callback can be normal received the data returned from the server, the data in the OriginalData, for byte [] array, the array data already processed byte sequence problem, can be used in the ByteBuffer directly
}
```

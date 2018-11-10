OkSocket is a Java library project designed to solve lightweight Socket communication, in order to enable developers to focus more on business logic, rather than TCP communication principles and some protocols. Make Socket communication more beautiful, suitable for large, medium and small Project, the rapid development of stable, maintainable, reliable Socket connection.
## OkSocket composition
* Socket Client
```groovy
   compile 'com.tonystark.android:socket:+'
```
```xml
   <dependency>
      <groupId>com.tonystark.android</groupId>
      <artifactId>socket</artifactId>
      <version>the last version</version>
      <type>pom</type>
   </dependency>
```
* Socket Server Plugin 
> This plugin need required the `Socket Client` library
```groovy
   compile 'com.tonystark.android:socket-server:+'
```
```xml
   <dependency>
      <groupId>com.tonystark.android</groupId>
      <artifactId>socket-server</artifactId>
      <version>the last version</version>
      <type>pom</type>
   </dependency>
```

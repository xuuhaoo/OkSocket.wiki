### OkSocket简介
<font size=2>OkSocket是一款基于阻塞式传统Socket的一款Socket客户端整体解决方案.您可以使用它进行简单的基于Tcp协议的Socket通讯,当然,也可以进行大数据量复杂的Socket通讯,支持单工,双工通讯.</font>

### Gradle依赖配置
* <font size=2>在项目工程下的build.gradle文件中添加如下配置</font>
    
```groovy
allprojects {
    repositories {
        jcenter()
    }
}
```
* <font size=2>在Module的build.gradle文件中添加如下配置</font>

```groovy
dependencies {
	//基本Socket客户端功能
	compile 'com.tonystark.android:socket:4.0.1'
	//如果您要使用server功能,需要依赖以下库.如果您只需要基本Socket客户端功能,不需要依赖以下server库
	compile 'com.tonystark.android:socket-server:4.0.1'
}
```
### Maven依赖配置

```xml
<!--基本Socket客户端功能-->
<dependency>
  <groupId>com.tonystark.android</groupId>
  <artifactId>socket</artifactId>
  <version>4.0.1</version>
  <type>pom</type>
</dependency>

<!--如果您要使用server功能,需要依赖以下库.如果您只需要基本Socket客户端功能,不需要依赖以下server库-->
<dependency>
  <groupId>com.tonystark.android</groupId>
  <artifactId>socket-server</artifactId>
  <version>4.0.1</version>
  <type>pom</type>
</dependency>
```

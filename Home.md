## 概述
基于对网络通讯场景的需求，所以我们需要一款高效，稳定，灵活，易用的网络通讯框架，之前有接触使用过Mina框架，也有过一些心得，对于在JAVA界广泛使用的这个两个很好的NIO框架，整体来说，Mina相对于Netty使用更为简单，学习门槛低，也足够稳定，在性能上，小数据量的传输(小于1KB)，Mina性能稍高于Netty，大数据量Netty的稳定性高与Mina，另外Netty 的结构开放度要大于Mina。

## 概念
[官网](http://netty.io/index.html)

[Netty在Facebook的使用PPT](http://normanmaurer.me/presentations/2014-facebook-eng-netty/slides.html#1.0)

## Netty4
Netty的框架结构：
```
                                            I/O Request
                                            via Channel or
                                        ChannelHandlerContext
                                                      |
  +---------------------------------------------------+---------------+
  |                           ChannelPipeline         |               |
  |                                                  \|/              |
  |    +---------------------+            +-----------+----------+    |
  |    | Inbound Handler  N  |            | Outbound Handler  1  |    |
  |    +----------+----------+            +-----------+----------+    |
  |              /|\                                  |               |
  |               |                                  \|/              |
  |    +----------+----------+            +-----------+----------+    |
  |    | Inbound Handler N-1 |            | Outbound Handler  2  |    |
  |    +----------+----------+            +-----------+----------+    |
  |              /|\                                  .               |
  |               .                                   .               |
  | ChannelHandlerContext.fireIN_EVT() ChannelHandlerContext.OUT_EVT()|
  |        [ method call]                       [method call]         |
  |               .                                   .               |
  |               .                                  \|/              |
  |    +----------+----------+            +-----------+----------+    |
  |    | Inbound Handler  2  |            | Outbound Handler M-1 |    |
  |    +----------+----------+            +-----------+----------+    |
  |              /|\                                  |               |
  |               |                                  \|/              |
  |    +----------+----------+            +-----------+----------+    |
  |    | Inbound Handler  1  |            | Outbound Handler  M  |    |
  |    +----------+----------+            +-----------+----------+    |
  |              /|\                                  |               |
  +---------------+-----------------------------------+---------------+
                  |                                  \|/
  +---------------+-----------------------------------+---------------+
  |               |                                   |               |
  |       [ Socket.read() ]                    [ Socket.write() ]     |
  |                                                                   |
  |  Netty Internal I/O Threads (Transport Implementation)            |
  +-------------------------------------------------------------------+
```

1. Channel是对所有协议通道的定义，在不同的场景里你需要指定使用何种实现类。例如(NioServerSocketChannel和NioSocketChannel，分别代表服务端使用Nio客户使用Nio)
1. 在服务端，Channel.parent指服务端的通道，Channel则代表客户端的连接，在ServerBootStrap中可以针对parent和children分别进行配置。
1. Netty也提供类似Mina过滤器链的模型来处理协议数据，这里则称作管道链(ChannelPipeline)
  网络中分输入流和输出流，在ChannelPipeline中，也分别体现了这种结构，Inbound代表输入流的处理，Outbound代表输出流的处理，Inbound和Outbound可以有N个，他们会按照添加的顺序执行。Inbound和Outbound相互间隔进行添加时不影响顺序，Inbound和Outbound独立进行顺序排列。可以理解实现Inbound的是解码器，Outbound的是编码器。
  可以理解实现Inbound的是解码器，Outbound的是编码器。
  一般的使用场景是将序列化集成进来，将对象和字节数据的转换交由对应的句柄进行处理！
1. 所有的辅助类功能类都是基于这两类的句柄定义实现的。
1. 默认情况下所有的句柄实现都是不共享的，也就是说，Netty对于每一个Channel都有一套完整的bound实力，要使用单例模式的句柄需要显示增加@ChannelHandler.Sharable注解。注意有部分实现是不允许共享句柄的。
1. EventLoopGroup是Netty提供线程池的实现。
1. 在服务端，分为BossLoopGroup和WorkLoopGroup，他们之间的区别是，BossLoopGroup为底层的网络通讯服务，WorkLoopGroup则是用来处理业务的线程池。
1. Netty提供了内存缓冲池的实现，包括heap和direct的内存，同时还有非池的实现。

## 使用说明
参考测试用例

## 结构介绍
```
                        NettyConfigure
        /|\                                         /|\
         .                                           .
    NettyServer                                 NettyClient
        /|\                                         /|\
         .                                           .
AbstractServerConfigure                 AbstractClientConfigure
        /|\                                         /|\
         .                                           .
    IOServer                                    IOConnector
```

1. 框架结构
  NettyConfigure是配置的根定义，以下分别有NettyServer和NettyClient的定义，AbstractServerConfigure和AbstractClientConfigure是基础实现抽象类，IOServer和IOConnector是具体实现类。
1. ChannelHandlerFactory定义句柄的工厂接口
  ChannelHandlerFactoryAdapter是工厂实现的适配器，使用了默认的编码器(DefaultByteArrayEncoderHandler)和解码器(DefaultIByteArrayDecoderHandler)，剩余的业务句柄没有实现。
1. DefaultChannelInitializer实现了Netty的ChannelInitializer<SocketChannel>接口，提供初始化Channel的能力。
在此实现中，提供了ReadTimeoutHandler和IdleStateHandler的集成，需要做超时和空闲处理的业务场景就可以打开配置，默认超时句柄关闭，空闲句柄开启。
1. DefaultConnectionPoolFactory客户端的连接池工程
  这个很简单，跟示例一样的简单，只是需要做连接池配置调整的话需要条件相关的配置。
1. BlockingRead是为了兼容bio风格的开发作的妥协，这个框架的主要作用是提供高性能的NIO通讯。Netty提供了Oio的实现，但是使用存在连接数的限制。
  为了保持整体结构不变，所有业务句柄的实现请继承BlockingReadHandlerAdapter类，这个适配类提供了同步阻塞读取的实现。
  在开启同步阻塞的配置后，你会收到一条日志警告： Blocking read is enabled, do not use it in server handler.
1. ServerOptionsConfigure和ClientOptionsConfigure为网络配置提供了一个简便的入口
  需要自定义网络配置的场景可以提供对应的实现类注入IOServer和IOConnector中。 
##  配置介绍
这里完整的介绍有哪些可选的配置，以及配置的效果是怎样的。

先介绍服务端和客户端的配置，IOServer和IOConnector。

1. setUseSingleton
  配置所有的句柄是否使用单例，默认false
1. setEnableTimeoutHandler
  是否开启超时句柄，setEnableTimeoutHandler是InboundHandler的一个实现，默认超时时间是90秒。
  注意：在超时启用后，超时发生时会抛出异常并关闭连接。
1. setEnableIdleHandler
  是否开启空闲句柄，空闲分为读空闲，写空闲，同时空闲，每次发生时会触发一个用户时间，默认读空闲30秒，写和同时禁用。
1. setTimeout
  修改超时时间
1. setReadIdleTime，setWriteIdleTime，setBothIdleTime
  修改空闲时间，0表示不启用空闲
1. setBossGroupSize，setWorkGroupSize，setBothGroupSize
  设置EventLoopGroup大小，在客户端只有setBossGroupSize方法。
1. setBossGroup，setWorkGroup
  显式注入EventLoopGroup，如果有注入就不会自动创建EventLoopGroup了
1. setNettyLogLevel
  在服务端设置Netty的日志级别，默认是INFO

工厂配置

1. setTimeout
  设置阻塞读取的超时时间，注意，这个跟超时句柄功能不一致的，单位也不一样，这里是毫秒，超时句柄单位是秒
1. setBlockingRead
  开启阻塞读取模式，开启这个功能而不使用会导致OutOfMemory错误！
1. setMaxDataLength
  在使用默认的编解码器时，会有数据报文长度的限制，默认最大2048字节。
1. setHeadLenType
  设置报文头部长度采用哪种数值，byte,short,int，默认short


# netty-demo
springboot + netty 非阻塞NIO模型


```
协议：google protobuf   
数据传输格式：消息总体长度 + 消息id + 消息体(protobuf对象)
开发工具：eclipse + maven + jdk1.8 + netty4.X + boot2.X
```
```
启动方式 -->正常springboot启动
注意事项：客户端对接C#，解码器与编码器中做了int类型的大小端字节转换 java客户端测试请自行删除
```
```
开发任务：
基于springboot+Netty+TCP+Protobuf实现的游戏后端服务器(TCP拆包与粘包、长连接握手认证、心跳机制、断线重连机制、消息重发机制、读写超时机制、离线消息、线程池)
1. 采用netty网络通信框架，同时支持Http，Socket，WebSocket
2. Google Protobuf 处理消息数据
3. 帧同步和状态同步混合实现
4. 通过zookeeper实现session管理
5. 通过mq 切分业务系统，实现数据库分流
6. 必要模块引入Groovy技术(实现修改线上bug无需重启服务器)
7. 日志分析
8. 实现自动化部署
9. 异步主动推送客户端消息
```
```
完成功能:
1. netty 服务器启动，对应消息处理(同步or异步)
2. Protobuf协议序列化，自定义编码解码
4. session的创建与销毁
9. 通过spring观察者模式，异步主动推送客户端消息
```
```
尚未成功，太难了！！！
```

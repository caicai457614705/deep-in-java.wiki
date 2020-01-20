# 简介
dubbo远程调用和把大象装进冰箱里一样分三步:
1. consumer找到producer——注册订阅
2. consumer方发起调用——动态代理
3. producer本地执行——反射  
### tips: dubbo 中默认使用 dubbo 协议，hessian 序列化，用 netty 负责网络通信，发送 tcp 请求。

## 注册订阅
简单来说就是 producer 提供服务，将 IP 端口应用名服务名版本号方法签名参数等元信息统统放到 zookeeper 指定目录下，然后 consumer 去该目录读取信息，于是乎就知道该怎么取调用 producer 了。
#### 举例：
小明提供了 HTTP 接口，跟小红说我的接口信息放到 redis 里面了，key 叫 xxx ，于是小红每次调用就取查 redis ，就知道了原来是用 get 方法，需要 id 参数

## 动态代理
一般 dubbo 都是调用都是 producer 方提供一个 API 包，你去调用这个包的接口，调用接口的时候就会通过动态代理，将入参类名方法名，封装到 dubbo 自己的参数对象中，然后使用 netty 发送 tcp 请求。

## 反射
这就很好理解了，知道了类名方法名还有参数，通过反射自然就能调用了。
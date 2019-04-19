## RPC背景与含义
```
单机时代:    
     我们将服务(函数写在本地)，直接调用即可
分布式时代:  
     我们的服务可能存在于远端服务器，但是我们不想更改代码，还是采用原来的函数，那么我们可以采用rpc，
对于业务来说，看到的还是原来的函数。由rpc框架负责将service请求发给服务器并返回给用户。
```

## RPC架构
![rpc架构图](http://www.hyhblog.cn/wp-content/uploads/2018/01/rpc_arch.png)
```html
1. register：
```

## 参考
> http://www.hyhblog.cn/2018/01/29/rpc_arch_future/
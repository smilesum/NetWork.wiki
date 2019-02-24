## ifconf
`保存所有的接口信息`

## ifreq
`用来保存某个接口的信息`

## ioctl
```c++
int ioctl(int fd, int request, ...)
获取网络接口的信息
fd：文件描述符
request: 要请求的信息
SIOCGIFCONF：获取所有接口的清单
request参数说明：https://blog.csdn.net/windeal3203/article/details/39320605
demo：http://www.voidcn.com/article/p-fbhqvapz-yd.html
```

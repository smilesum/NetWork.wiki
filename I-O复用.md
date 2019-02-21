## select
```c++
int select(int maxfd, fd_set *readset, fd_set *writeset, fd_set *exceptset, struct timeval *timeout)
/*
arg:
1. maxfd,加入的最大文件描述符+1
2. readset：关心读事件发生时的套接字集合
3. writeset:关心写事件发生时的套接字集合
4. except: 关心异常事件发生时的套接字集合
5. timeout:指定超时时间
return:
<0:发生异常
=0:超时退出
>0:有事件发生
*/

typedef	struct fd_set {
	__int32_t	fds_bits[__DARWIN_howmany(__DARWIN_FD_SETSIZE, __DARWIN_NFDBITS)];
} fd_set;
/*
传入参数时：fd_set:某bit位为1，代表我们关心该事件
select返回后:某bit为1，代表该事件发生
*/
```
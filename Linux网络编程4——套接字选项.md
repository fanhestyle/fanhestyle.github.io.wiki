# 1. 简介

套接字的选项非常丰富，包括的内容在IP层面和TCP、UTP、SCTP层面等非常广泛，本文简单介绍这些选项   

设置/获取 这些选项的API有2个： setsockopt和 getsockopt

```
       #include <sys/types.h>          /* See NOTES */
       #include <sys/socket.h>

       int getsockopt(int sockfd, int level, int optname,
                      void *optval, socklen_t *optlen);
       int setsockopt(int sockfd, int level, int optname,
                      const void *optval, socklen_t optlen);

```
套接字选项按照设置的套接字类型大概可以分5类：   

- 1. 通用套接字选项   

- 2. IPv4套接字选项  

- 3. IPv6套接字选项  

- 4. TCP相关套接字选项 

- 5. SCTP相关套接字选项  

由于选项众多，不可能一下全部记住，刚开始阅读的时候建议只是过一遍，脑子里有个印象即可，之后用到的时候去查。 以下记录几个关键的选项（不全）   
 
# 2. 通用选项  

## 2.1 SO_KEEPALIVE 心跳包 

用来保活的数据包，一般2小时发一次。该报文一般是服务端发送到，客户端如果发送也可以。但是一般来说客户端使用应用层的做法来处理而不是使用这个套接字    

## 2.2 SO_LINGER

这个选项是用来处理tcp/sctp中调用close之后内核的行为，如果没有设置这个选项，内核默认的行为是：   
（1）close立刻返回  
（2）如果发送缓冲区中还有数据，那么内核会尝试将这些数据发送到对面  






































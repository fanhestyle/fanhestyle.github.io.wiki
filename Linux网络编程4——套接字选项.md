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

SO_LINGER需要使用一个结构体来进行设置 

```
struct linger {
   int l_onoff;    /* linger active */
   int l_linger;   /* how many seconds to linger for */
};

```
根据这个结构体取值不同，有如下的情况：  
（1）l_onoff = 0，那么l_linger忽略，行为就是上面介绍的系统默认行为（close立刻返回）   
（2）l_onoff = 1, l_linger = 0    
这样设置之后，行为如下：
- 丢弃任何在缓冲区中未发送的数据  
- 发送RST给对面，而不是发送FIN   

（3）l_onoff = 1, l_linger > 0，行为如下：  
- 调用close之后，如果缓冲区中还有数据，那么进程会被阻塞（close调用阻塞住），等待数据被发送  
- 如果数据还没发完（发送和等待对面的ACK）的时候，l_linger指定的时间到了，那么程序返回EWOULDBLOCK，并且丢弃所以还没来得及发送的数据  
- 如果数据发送完，那么皆大欢喜，一切正常结束   

tips：设置l_onoff = 1, l_linger > 0之后，我们一定要检查close的调用返回值是否是 EWOULDBLOCK，以保证我们缓冲区中数据被顺利发送完毕  

socket设置这个参数的目的(l_onoff=1,l_linger>0)是保证我们这一端发送到数据在我们关闭之前确保所有的数据都被对面接收到了。  

![截图 2022-06-27 14-57-02](https://user-images.githubusercontent.com/7200719/175878285-3440c070-24f2-4d74-8f51-f3a1a5fd0670.png)

## 2.3 SO_REUSEADDR 和 SO_REUSEPORT  

SO_REUSEADDR对于TCP来说：可以让多个不同的IP地址（多宿主机）绑定到同一个相同的端口（但是不能让绑定在两个完全一样的IP地址和端口上）  
SO_REUSEADDR对于UDP来说，可以让两个socket上完全绑定相同的IP地址和相同的端口（一般是用在多播场合）  

tips：SO_REUSEADDR的使用建议：（1）对于tcp服务器，在bind之前，建议设置SO_REUSEADDR    

# 3. IPv4套接字选项 
这一分类的枚举值是： IPPROTO_IP  

# 4. IPv6套接字  

包括两个分类：  
（1）IPPROTO_ICMPV6  ： ICMP6的选项，目前仅仅只有一个  
（2）IPPROTO_IPV6： 剩下的所有都隶属于这个分类  

# 5. TCP套接字选项  IPPROTO_TCP

## 5.1 TCP_MAXSEG 设置tcp的MSS  
## 5.2 TCP_NODELAY 设置是否关闭Nagle算法（默认情况下Nagle算法是开启的）  
## 5.3 


# 6. SCTP套接字选项  

























































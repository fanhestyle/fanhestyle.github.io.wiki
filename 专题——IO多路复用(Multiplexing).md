# 1. 概述 

IO多路复用（也称IO多路转接）在APUE一书中被归类为高级IO，在Linux中的实现包括三个函数   

- select   
- poll  
- epoll   

IO多路复用是使用场景是当我们阻塞在多个描述符的时候，IO多路复用可以返回任何接收到数据的文件描述符，这样我们可以进行下一步的动作  

# 2. Linux中基本的5种IO模型  

1. 阻塞IO （blocking I/O）
2. 非阻塞IO （nonblocking IO）  
3. IO多路复用 （IO multiplexing）  
4. 信号驱动IO （signal driven IO）  
5. 异步IO （asynchronous IO）  

在Socket上的调用IO分为两个阶段：（1）等待数据准备好（等待数据从对端发送过来） （2）将数据从内核拷贝到应用层   

1. 阻塞IO：一直等待2个阶段完成才返回  
2. 非阻塞IO：第一个阶段一直查询，数据准备好后查询成功，接着拷贝数据  
3. IO多路复用：第一个阶段完成的时候，通知进程数据已经准备好，接着拷贝数据 （优势在于可以监控多个描述符）  
   -- 可以使用多线程+阻塞IO模拟IO多路复用，但是IO多路复用是单进程单线程的程序，相对处理起来比较容易  
  
4. 信号驱动IO：第一阶段准备好之后发送SIGIO信号给进程，接着拷贝数据，（优势在于第一阶段不用阻塞）    
5. 异步IO：直接2个阶段全部完成之后才通知应用进程   

# 3. select函数  

```
#include <sys/select.h>

int select(int nfds, fd_set *readfds, fd_set *writefds,
                  fd_set *exceptfds, struct timeval *timeout);

struct timeval {
  long tv_sec;
  long tv_usec;
};

void FD_CLR(int fd, fd_set *set);
int  FD_ISSET(int fd, fd_set *set);
void FD_SET(int fd, fd_set *set);
void FD_ZERO(fd_set *set);

int pselect(int nfds, fd_set *readfds, fd_set *writefds,
          fd_set *exceptfds, const struct timespec *timeout,
          const sigset_t *sigmask);

```

select最后一个参数timeout的设置情况：  
1. 永远等待，设置 NULL  
2. 等待一个固定的时长，正常设置值即可  
3. 完全不等待，只是轮询一遍（timeval的两个成员都必须设置为0）   

tips：**在前两种情况中，select会被到来的信号打断（从而使得select返回错误EINTR) **  

select中间的三个参数分别标识监听： 读、写、异常（描述符集）   

- 异常情况：   
  （1）out-of-band数据到达socket（带外数据）  
  （2）伪终端处理过程中的一种情况【暂时不需要了解】  

- 读集合： 
  （1）接收到的字节数大于socket接收缓冲区的低水位值  
  （2）socket半关闭时，读的一侧关闭了  
  （3）监听的时listen socket同时完成三次握手的数量>0  
  （4）socket出错了（内部有一个错误标志位存在）  

- 写集合：  
  （1）

备注：如果socket出错，那么socket被认为是read和write set集合都被设置   


返回值： > 0：标识有多少个描述符接收到了事件； = 0：时间到了，但是还没有任何事件到来 < 0：出错了   

tips：select的中间这三个参数是值-结果参数（value-result）因此需要在使用前设置，使用之后可以从中获取信息，但是也正是这个特性，导致select不好用，每次重新启用的时候都需要再设置一遍描述符集，非常的麻烦   

第一个参数nfds，是描述符最大值+1,这样主要是方便内核遍历的过程中for循环有一个上限值   

# 4. 使用select改进之前的echo程序   


































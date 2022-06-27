# 1. 简介

在Linux中为了提供更好的性能表现，在poll的基础上Linux提供了epoll调用  

# 2. 讨论前的准备：水平触发和边缘触发  

水平触发：标记一个文件描述符已经就绪，可以无阻塞的读取它了   
边缘触发：标记一个文件描述符发生了变化  

水平触会一直标识一个文件是可读写的，因此我们处理它的时候更加随意，可以在得知文件可读之后不用一次性读取所有的数据（因为之后这个水平触发还会被触发）  

边缘触发则完全不一样，它有点类似于信号的感觉，一旦在文件描述符可写的时候触发一次，之后如果文件描述符没有变化，那么它再也不会触发了。于是我们处理它的方式需要：  

- 将被边缘触发监控的文件描述符读写IO设置为Non-Blocking   
- 一旦边缘触发了，我们需要在一个循环内一直读写直到IO返回EWOULDBLOCK(或者EAGAIN）   

以下调用的IO模式是：   

![截图 2022-06-27 08-20-07](https://user-images.githubusercontent.com/7200719/175839889-d74b9995-3fee-4c76-a96a-557dca361c20.png)

# 3. 什么叫文件描述符已经就绪？ 

文件描述符已经就绪这个描述有点抽象，实际上是指：文件描述符可以在上面进行读写IO，不管是否在底层发生了数据传输，对于不同类型的文件的具体含义：   

### 普通文件  

select如果监听普通文件，那么总是会被认为是可读写的，会立刻返回，如果使用poll同样也是这样，返回中的revents会被设置为POLLIN和POLLOUT都有  


### 终端和伪终端  

![截图 2022-06-27 08-32-55](https://user-images.githubusercontent.com/7200719/175840437-20f7dfbd-2baa-4491-b471-e771efa1f3c6.png)

### 管道和FIFO(匿名管道和命名管道）  

![截图 2022-06-27 08-42-28](https://user-images.githubusercontent.com/7200719/175840939-08f8c91e-8c67-491d-a53f-07f9662a0385.png)

### Socket套接字 

![截图 2022-06-27 08-45-30](https://user-images.githubusercontent.com/7200719/175841094-49c3568f-09ec-4b0b-bd01-a81d35d9545a.png)

# 4. 为什么会出现epoll，select和poll有什么问题吗？  

![截图 2022-06-27 08-48-09](https://user-images.githubusercontent.com/7200719/175841242-1f7ec2f1-c931-4ae3-ab0b-d368ad456657.png)


# 5. epoll基本使用流程  

epoll API的使用需要使用epoll描述符，这个描述符的作用有：  
- 记录进程中监控的文件描述符—— interest list  

- 维护处于就绪的文件描述符列表——ready list  

epoll由3个系统调用组成：   

- epoll_create 创建epoll描述符  
- 调用epoll_ctl操作interest list  
- 调用epoll_wait返回与epoll实例相关联的就绪列表中的成员    

```
#include <sys/epoll.h>

int epoll_create(int size);   
成功返回>0的描述符，失败返回-1
```

```
int epoll_ctl(int epfd, int op, int fd, struct epoll_event *ev);
返回值：0成功，-1失败
```
tips： epoll不能设置普通文件或目录描述符，会返回（EPERM错误）      

op取值：   

EPOLL_CTL_ADD  
EPOLL_CTL_MOD   
EPOLL_CTL_DEL   

```
struct epoll_event{
  uint32_t   events;
  epoll_data_t data;
};

typedef union epoll_data{
  void *ptr;
  int fd;
  uint32_t u32;
  uint64_t u64;
}epoll_data_t;
```

```
int epoll_wait(int epfd, struct epoll_event *evlist, int maxevents, int timeout);
返回就绪的描述符数量，0标识超时，-1标识出错【和poll以及select类似】
```

# 6. epoll的边缘触发编码方式  

![截图 2022-06-27 09-41-03](https://user-images.githubusercontent.com/7200719/175844760-70561b07-fa3a-45c3-a7ad-4af76ccf02ce.png)


# 7. 边缘触发文件描述符starve现象的处理方式 


假设我们采用边缘触发通知监视多个文件描述符,其中一个处于就绪态的文件描述符上有着大量的输入存在(可能是一个不间断的输入流)。如果在检测到该文件描述符处于就绪态后,我们将尝试通过非阻塞式的读操作将所有的输入都读取,那么此时就会有使其他的文件描述符处于饥饿状态的风险存在(即,在我们再次检查这些文件描述符是否处于就绪态并执行 I/O 操作前会有很长的一段处理时间)。该问题的一种解决方案是让应用程序维护一个列表,列表中存放着已经被通知为就绪态的文件描述符。通过一个循环按照如下方式不断处理。

1. 调用 epoll_wait()监视文件描述符,并将处于就绪态的描述符添加到应用程序维护的列表中。如果这个文件描述符已经注册到应用程序维护的列表中了,那么这次监视操作的超时时间应该设为较小的值或者是 0。这样如果没有新的文件描述符成为就绪态,应用程序就可以迅速进行到下一步,去处理那些已经处于就绪态的文件描述符了。  


2.在应用程序维护的列表中,只在那些已经注册为就绪态的文件描述符上进行一定限度的 I/O 操作(可能是以轮转调度(round-robin)方式循环处理,而不是每次 epoll_wait()调 用 后 都 从 列 表 头 开 始 处 理 )。 当 相 关 的 非 阻 塞 I/O 系 统 调 用 出 现 EAGAIN 或 EWOULDBLOCK 错误时,文件描述符就可以从应用程序维护的列表中移除了。  


# 8. 信号的处理  

信号的处理有3种方式：   

1. 使用select、poll、epoll的信号版本  pselect ppoll epoll_pwait   

2. 使用一种称之为self-pipe的技巧   

3. 使用 signalfd 调用


# 9. 使用epoll来修改之前的客户端和服务端程序   


客户端   

```

```

服务端  

```

```
















































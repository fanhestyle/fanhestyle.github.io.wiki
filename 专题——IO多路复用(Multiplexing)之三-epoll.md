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

static void str_cli(FILE *fp, int sockfd)
{
    char buf[MAXLINE];
    fd_set rdset;
    bool stdio_eof = false;
    int n;

    // struct pollfd pfds[2];
    int epfd = epoll_create(5);
    if (epfd < 0)
    {
        perror("epoll_create()");
        exit(1);
    }

    // add socketfd
    struct epoll_event sockevent;
    sockevent.events = EPOLLIN;
    sockevent.data.fd = sockfd;
    int err = epoll_ctl(epfd, EPOLL_CTL_ADD, sockfd, &sockevent);
    if (err < 0)
    {
        perror("epoll_ctl()");
        exit(1);
    }

    // add file fd
    struct epoll_event fileevent;
    fileevent.events = EPOLLIN;
    fileevent.data.fd = fileno(fp);
    err = epoll_ctl(epfd, EPOLL_CTL_ADD, fileno(fp), &fileevent);
    if (err < 0)
    {
        perror("epoll_ctl()");
        exit(1);
    }

    struct epoll_event revents[FDNUM];

    while (true)
    {
        int nread = epoll_wait(epfd, revents, FDNUM, -1);
        if (nread < 0)
        {
            if (nread == EINTR)
            {
                continue;
            }

            perror("epoll_wait()");
            exit(1);
        }

        for (int i = 0; i < FDNUM; i++)
        {
            if (revents[i].data.fd == sockfd && (revents[i].events & EPOLLIN))
            {
                if (0 == (n = read(sockfd, buf, MAXLINE)))
                {
                    if (true == stdio_eof)
                    {
                        return;
                    }
                    else
                    {
                        fprintf(stderr, "str_cli: server terminated prematurely!\n");
                        exit(1);
                    }
                }
                else if (n < 0)
                {
                    perror("read()");
                    exit(1);
                }
                writen(STDOUT_FILENO, buf, n);
            }

            if (revents[i].data.fd == fileno(fp) && (revents[i].events & EPOLLIN))
            {
                if (0 == (n = read(fileno(fp), buf, MAXLINE)))
                {
                    stdio_eof = true;
                    shutdown(sockfd, SHUT_WR);
                    epoll_ctl(epfd, EPOLL_CTL_DEL, fileno(fp), NULL);
                    continue;
                }
                else if (n < 0)
                {
                    if (EINTR == errno)
                    {
                        continue;
                    }
                    else
                    {
                        perror("read()");
                        exit(1);
                    }
                }

                writen(sockfd, buf, n);
            }
        }
    }
}

```

服务端  

```
int main(int argc, char **argv)
{
    int listenfd, connfd;
    pid_t childpid;
    struct sockaddr_in cliaddr, servaddr;
    socklen_t clilen;
    int err;

    listenfd = socket(AF_INET, SOCK_STREAM, 0);
    if (listenfd < 0)
    {
        perror("socket()");
        exit(1);
    }

    bzero(&servaddr, sizeof(servaddr));
    servaddr.sin_family = AF_INET;
    servaddr.sin_port = htons(SERV_PORT);
    servaddr.sin_addr.s_addr = htonl(INADDR_ANY);

    err = bind(listenfd, (struct sockaddr *)&servaddr, sizeof(servaddr));
    if (err < 0)
    {
        perror("bind()");
        exit(1);
    }

    err = listen(listenfd, LISTENQ);
    if (err < 0)
    {
        perror("listen()");
        exit(1);
    }

    int epfd = epoll_create1(0);
    if (epfd < 0)
    {
        perror("epfd");
        exit(1);
    }

    struct epoll_event listen_event;
    listen_event.events = EPOLLIN;
    listen_event.data.fd = listenfd;
    err = epoll_ctl(epfd, EPOLL_CTL_ADD, listenfd, &listen_event);

    int maxClientValue = 1;
    struct epoll_event revents[MAXFDS];

    while (true)
    {
        int nread = epoll_wait(epfd, revents, maxClientValue, -1);

        if (nread < 0)
        {
            if (errno == EINTR)
                continue;
            perror("poll()");
            exit(1);
        }

        for (int i = 0; i < nread; i++)
        {
            struct epoll_event one_event = revents[i];

            if (one_event.data.fd == listenfd && (one_event.events & EPOLLIN))
            {
                clilen = sizeof(cliaddr);

                connfd = accept(listenfd, (struct sockaddr *)&cliaddr, &clilen);
                if (connfd < 0)
                {
                    perror("accept()");
                    continue;
                }
                char cliaddr_str[INET_ADDRSTRLEN];
                inet_ntop(AF_INET, (void *)&cliaddr.sin_addr, cliaddr_str, INET_ADDRSTRLEN);
                fprintf(stdout, "received from %s:%d\n", cliaddr_str, htons(cliaddr.sin_port));

                struct epoll_event new_connect;
                new_connect.data.fd = connfd;
                new_connect.events = EPOLLIN;
                epoll_ctl(epfd, EPOLL_CTL_ADD, connfd, &new_connect);

                maxClientValue++;
                if (maxClientValue > MAXFDS)
                {
                    fprintf(stderr, "too many clients!\n");
                    exit(1);
                }
            }
            else
            {
                ssize_t n;
                char buf[MAXLINE];

            again:
                if ((n = read(one_event.data.fd, buf, MAXLINE)) > 0)
                {
                    writen(one_event.data.fd, buf, n);
                }
                else if (n < 0)
                {
                    if (errno == EINTR)
                        goto again;
                    else
                    {
                        fprintf(stderr, "client abort!\n");
                        close(one_event.data.fd);
                        maxClientValue--;
                    }
                }
                else if (n == 0)
                {
                    fprintf(stdout, "client terminated.\n");
                    close(one_event.data.fd);
                    maxClientValue--;
                }
            }
        }
    }
}

```


















































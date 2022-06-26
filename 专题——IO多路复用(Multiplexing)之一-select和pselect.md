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
  基本和读集合类似，不过缓冲区是写出缓冲区

备注：如果socket出错，那么socket被认为是read和write set集合都被设置   


返回值： > 0：标识有多少个描述符接收到了事件； = 0：时间到了，但是还没有任何事件到来 < 0：出错了   

tips：select的中间这三个参数是值-结果参数（value-result）因此需要在使用前设置，使用之后可以从中获取信息，但是也正是这个特性，导致select不好用，每次重新启用的时候都需要再设置一遍描述符集，非常的麻烦   

第一个参数nfds，是描述符最大值+1,这样主要是方便内核遍历的过程中for循环有一个上限值   

# 4. 使用select改进之后的echo程序   

客户端的修改：   

```
int max(int fd1, int fd2)
{
    return fd1 > fd2 ? fd1 : fd2;
}

static void str_cli(FILE *fp, int sockfd)
{
    char sendline[MAXLINE], recvline[MAXLINE];
    fd_set rdset;

    while (true)
    {
        FD_ZERO(&rdset);
        FD_SET(fileno(fp), &rdset);
        FD_SET(sockfd, &rdset);

        int err = select(max(fileno(fp), sockfd) + 1, &rdset, NULL, NULL, NULL);
        if (err < 0)
        {
            perror("select()");
            exit(1);
        }

        if (FD_ISSET(sockfd, &rdset))
        {
            if (readline(sockfd, recvline, MAXLINE) == 0)
            {
                fprintf(stderr, "str_cli: server terminated prematurely!\n");
                exit(1);
            }
            fputs(recvline, stdout);
        }

        if (FD_ISSET(fileno(fp), &rdset))
        {
            if (fgets(sendline, MAXLINE, fp) != NULL)
            {
                writen(sockfd, sendline, strlen(sendline));
            }
        }
    }
}

```

# 5. 继续改进  

以上程序有两个缺陷：   
1. 如果输入是重定向而不是从命令行输入，那么可能导致打印出来的数据丢失（原因在于我们发送完数据之后直接close关闭了套接字，后续可能还有来自服务端的数据并无法接收）   
2. 我们使用stdio，stdio自身带有缓冲区，它们的缓冲区和select的作用会有不协调的地方。比如可能出现这样一种现象：我们的缓冲区中明明有数据，但是还是阻塞在select 

解决方案：  
1. 使用socket的半关闭 shutdown调用   
2. 不要使用stdio，直接使用sysio   

```
static void str_cli(FILE *fp, int sockfd)
{
    char buf[MAXLINE];
    fd_set rdset;
    bool stdio_eof = false;
    int n;

    while (true)
    {
        FD_ZERO(&rdset);

        if (false == stdio_eof)
            FD_SET(fileno(fp), &rdset);

        FD_SET(sockfd, &rdset);

        int err = select(max(fileno(fp), sockfd) + 1, &rdset, NULL, NULL, NULL);
        if (err < 0)
        {
            perror("select()");
            exit(1);
        }

        if (FD_ISSET(sockfd, &rdset))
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

        if (FD_ISSET(fileno(fp), &rdset))
        {
            if (0 == (n = read(fileno(fp), buf, MAXLINE)))
            {
                stdio_eof = true;
                shutdown(sockfd, SHUT_WR);
                FD_CLR(fileno(fp), &rdset);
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

``` 

# 6. 修改服务端程序  

服务端如何从多进程修改成IO-Multiplexing呢？ 通过书上的程序，我们知道：   
（1）使用一个FD_SETSIZE大小的数组来存储当前已经连接的客户端  
（2）跟踪当前需要监听的文件描述符的最大值   

对于（2）很好理解，因为我们需要传一个参数给select函数，但是对于1稍微有点绕。我最初的想法是：我们可以只用一个数组array，这个数据用来存储文件描述符，并且通过读取文件描述符的值来获取rset。也就是说每次构造rset的时候遍历一遍这个数组array，就得到rset去设置select中的read-set参数    

后来我想了想，发现如果不单独使用一个数组client（就像书中的做法）来记录当前正在通信的客户端的话，用这个array数组记录的话，处理起来有点麻烦。因为我们不确定进程中的其他文件描述符的状况（比如是否有0,1,2被打开着）因此我们在使用array构建rset的时候就需要额外的判断，另外我们每次构造rset都遍历一遍数组效率也有点低   

```
#include "utils.h"
#include <arpa/inet.h>
#include <errno.h>
#include <fcntl.h>
#include <signal.h>
#include <stdbool.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/socket.h>
#include <sys/types.h>
#include <sys/wait.h>
#include <unistd.h>

/*
modified Version to use IO-multiplexing instead of fork a child process
*/

#define SERV_PORT 8899
#define LISTENQ 1024
#define MAXLINE 1024

int max(int fd1, int fd2)
{
    return fd1 > fd2 ? fd1 : fd2;
}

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

    int maxClientCnt = 0;
    int maxfdCnt = listenfd;
    fd_set fdsets, rset;

    int clients[FD_SETSIZE];
    for (int i = 0; i < FD_SETSIZE; i++)
        clients[i] = -1;

    FD_SET(listenfd, &fdsets);

    while (true)
    {
        rset = fdsets;
        int nread = select(maxfdCnt+1, &rset, NULL, NULL, NULL);
        if (nread < 0)
        {
            perror("select()");
            exit(1);
        }

        if (FD_ISSET(listenfd, &rset))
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

            maxfdCnt = max(maxfdCnt, connfd);
            FD_SET(connfd, &fdsets);

            int i;
            for (i = 0; i < FD_SETSIZE; i++)
            {
                if (clients[i] == -1)
                {
                    clients[i] = connfd;
                    break;
                }
            }
            if (i == FD_SETSIZE)
            {
                fprintf(stderr, "too many clients!\n");
                exit(1);
            }

            if (i > maxClientCnt)
                maxClientCnt = i;

            --nread;
            if (nread <= 0) //如果select捕获到底描述符已经处理完了【只有listenfd】，那么直接返回
                continue;
        }

        for (int i = 0; i <= maxClientCnt; i++)
        {
            if (clients[i] < 0)
                continue;

            if (FD_ISSET(clients[i], &rset))
            {
                ssize_t n;
                char buf[MAXLINE];

            again:
                if ((n = read(clients[i], buf, MAXLINE)) > 0)
                {
                    writen(clients[i], buf, n);
                }
                else if (n < 0 && errno == EINTR)
                    goto again;
                else if (n == 0)
                {
                    FD_CLR(clients[i], &fdsets);
                    close(clients[i]);
                    clients[i] = -1;
                }
            }
            --nread;
            if (nread <= 0)
                break;
        }
    }
}

```

# 7. pselect的使用  

```
int pselect(int nfds, fd_set *readfds, fd_set *writefds,
                   fd_set *exceptfds, const struct timespec *timeout,
                   const sigset_t *sigmask);

```


pselect和select的区别有3点：   

1. pselect使用timespec结构体来作为时间参数而select使用timeval，精度更高  
  
2. pselect不会修改timespec的值，但是select会修改timeval的值（select在linux上的实现和posix不符，posix要求不修改）  
3. pselect多了一个信号掩码的参数   

pselect如果设置信号掩码之后的执行过程如下：   
（1）首先使用sigmask参数中的信号掩码来替换当前进程的信号掩码值  
（2）执行select函数 【此过程不会被sigmask中设置的信号打断】   
（3）恢复进程原先的信号掩码值  

注意pselect并不是=select加上(1)(3)的直接封装，此处仅仅是告知其作用，pselect相当于select这3步的原子操作   


![20150910170548939](https://user-images.githubusercontent.com/7200719/175806736-0cb410a4-b10b-4d6d-af01-ac94404f8f6d.png)

![20150910170559166](https://user-images.githubusercontent.com/7200719/175806777-d00eea98-d12a-4c5d-8c79-d56886f33311.png)

注意：pselect一般是用来监听文件描述符+指定信号的，它不是用来作为阻塞信号之用，而是用来捕获信号的，一个简单的使用如下：  

```
sigset_t newmask, oldmask, zeromask;
sigemptyset(&zeromask);
sigemptyset(&newmask);
sigaddset(&newmask, SIGINT);
sigprocmask(SIG_BLOCK, &newmask, &oldmask); /* block SIGINT */
if (intr_flag)
    handle_intr();
/* handle the signal */
if ( (nready = pselect ( ... , &zeromask)) < 0) {
    if (errno == EINTR) {
       if (intr_flag)
       handle_intr ();
    }
...
}
```













  


































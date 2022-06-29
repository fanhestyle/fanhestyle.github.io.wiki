# 1. 简介

我们最常使用的套接字其实是阻塞套接字，阻塞的情况分为4种：  

1. 输入阻塞   

在一个阻塞的TCP套接字上调用read系列函数  

2. 输出阻塞  

在一个阻塞的TCP套接字上调用write系列函数  

3. accept函数  

当队列满了后，accept调用会被阻塞在一个阻塞的TCP套接字上  

4. connect函数  

connect调用会引发三次握手，如果对面比较忙，那么一个connect调用会阻塞在阻塞的TCP套接字上  


# 2. 非阻塞IO示例程序   

tips：非阻塞IO会为程序带来极大的复杂度，一般非阻塞IO的程序可以使用**有限状态机**的编程思路进行编码，尽管如此非阻塞IO还是减少使用，因为它确实比较麻烦    
本示例还是echo的例子，只不过使用nonblocking io实现    

客户端 （服务端不变，还是之前的服务端）    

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
#include <sys/time.h>
#include <sys/types.h>
#include <sys/wait.h>
#include <time.h>
#include <unistd.h>

#define SERV_PORT 8899

int max(int fd1, int fd2)
{
    return fd1 > fd2 ? fd1 : fd2;
}

char *gf_time(void)
{
    struct timeval tv;
    static char str[30];
    char *ptr;

    if (gettimeofday(&tv, NULL) < 0)
    {
        fprintf(stderr, "gettimeofday error\n");
    }

    ptr = ctime(&tv.tv_sec);
    strcpy(str, &ptr[1]);

    snprintf(str + 8, sizeof(str) - 8, ".%06ld", tv.tv_usec);

    return str;
}

static void str_cli(FILE *fp, int sockfd)
{
    int maxfdp1, val, stdineof;

    ssize_t n, nwritten;
    fd_set rset, wset;
    char to[MAXLINE], fr[MAXLINE];
    char *toiptr, *tooptr, *friptr, *froptr;

    val = fcntl(sockfd, F_GETFL, 0);
    fcntl(sockfd, F_SETFL, val | O_NONBLOCK);

    val = fcntl(STDIN_FILENO, F_GETFL, 0);
    fcntl(STDIN_FILENO, F_SETFL, val | O_NONBLOCK);

    val = fcntl(STDOUT_FILENO, F_GETFL, 0);
    fcntl(STDOUT_FILENO, F_SETFL, val | O_NONBLOCK);

    toiptr = tooptr = to;
    friptr = froptr = fr;
    stdineof = false;

    maxfdp1 = max(max(STDIN_FILENO, STDOUT_FILENO), sockfd) + 1;

    while (true)
    {
        FD_ZERO(&rset);
        FD_ZERO(&wset);
        if (stdineof == false && toiptr < &to[MAXLINE])
            FD_SET(STDIN_FILENO, &rset);
        if (friptr < &fr[MAXLINE])
            FD_SET(sockfd, &rset);
        if (tooptr != toiptr)
            FD_SET(sockfd, &wset);
        if (froptr != friptr)
            FD_SET(STDOUT_FILENO, &wset);
        select(maxfdp1, &rset, &wset, NULL, NULL);

        // handle events

        if (FD_ISSET(STDIN_FILENO, &rset))
        {
            if ((n = read(STDIN_FILENO, toiptr, &to[MAXLINE] - toiptr)) < 0)
            {
                if (errno == EWOULDBLOCK)
                {
                    fprintf(stderr, "read error on stdin");
                }
            }
            else if (n == 0)
            {
                fprintf(stderr, "%s: EOF on stdin\n", gf_time());
                stdineof = true;
                if (tooptr == toiptr)
                    shutdown(sockfd, SHUT_WR);
            }
            else
            {
                fprintf(stderr, "%s: read %ld bytes from stdin\n", gf_time(), n);
                toiptr += n;
                FD_SET(sockfd, &wset);
            }
        }

        if (FD_ISSET(sockfd, &rset))
        {
            if ((n = read(sockfd, friptr, &fr[MAXLINE] - friptr)) < 0)
            {
                if (errno != EWOULDBLOCK)
                {
                    fprintf(stderr, "read error on socket\n");
                }
            }
            else if (n == 0)
            {
                fprintf(stderr, "%s: EOF on socket\n", gf_time());
                if (stdineof)
                    return;
                else
                {
                    fprintf(stderr, "str_cli: server terminated prematurely!\n");
                    exit(1);
                }
            }
            else
            {
                fprintf(stderr, "%s: read %ld bytes from socket\n", gf_time(), n);
                friptr += n;
                FD_SET(STDOUT_FILENO, &wset);
            }
        }

        if (FD_ISSET(STDOUT_FILENO, &wset) && ((n = friptr - froptr) > 0))
        {
            if ((nwritten = write(STDOUT_FILENO, froptr, n)) < 0)
            {
                if (errno != EWOULDBLOCK)
                    fprintf(stderr, "write error to stdout\n");
            }
            else
            {
                fprintf(stdout, "%s: wrote %ld bytes to stdout\n", gf_time(), nwritten);
                froptr += nwritten;
                if (froptr == friptr)
                    froptr = friptr = fr;
            }
        }

        if (FD_ISSET(sockfd, &wset) && ((n = toiptr - tooptr) > 0))
        {
            if ((nwritten = write(sockfd, tooptr, n)) < 0)
            {
                if (errno != EWOULDBLOCK)
                    fprintf(stderr, "write error to socket!\n");
            }
            else
            {
                fprintf(stdout, "%s: wrote %ld bytes to socket\n", gf_time(), nwritten);
                tooptr += nwritten;
                if (tooptr == toiptr)
                {
                    tooptr = toiptr = to;
                    if (stdineof)
                        shutdown(sockfd, SHUT_WR);
                }
            }
        }
    }
}

int main(int argc, char **argv)
{
    int sockfd;
    int err;
    struct sockaddr_in servadd;

    if (argc != 2)
    {
        fprintf(stderr, "Usage:%s <IPaddress>\n", argv[0]);
        exit(1);
    }

    sockfd = socket(AF_INET, SOCK_STREAM, 0);
    if (sockfd < 0)
    {
        perror("socket()");
        exit(1);
    }

    bzero(&servadd, sizeof(servadd));
    servadd.sin_family = AF_INET;
    servadd.sin_port = htons(SERV_PORT);
    err = inet_pton(AF_INET, argv[1], &servadd.sin_addr);
    if (err < 0)
    {
        perror("inet_pton()");
        exit(1);
    }

    err = connect(sockfd, (struct sockaddr *)&servadd, sizeof(servadd));
    if (err < 0)
    {
        perror("connect()");
        exit(1);
    }
    str_cli(stdin, sockfd);

    exit(0);
}

```

# 3. 修改为阻塞IO方式  

在unp一书中给出了非阻塞io的特点，它可能相对来说效率更高，书中比较了各种实现方案编码的echo程序的效率，如下图所示：  

![截图 2022-06-29 09-45-29](https://user-images.githubusercontent.com/7200719/176333314-3ff2b581-9b7b-4edd-8a3c-9a8619e0d63b.png)

可以看到非阻塞IO确实提高了程序的性能，因此我们当遇到性能瓶颈的时候，可以考虑尝试使用非阻塞IO,看是否可以改善程序   

tips：unp提到：一般我们需要使用非阻塞IO的场合都可以使用多进程或者多线程来取代它    

以下是修改为多进程的echo程序客户端   

```
static void str_cli(FILE *fp, int sockfd)
{
    pid_t pid;
    char sendline[MAXLINE], recvline[MAXLINE];

    if ((pid = fork()) == 0)
    {
        while (readline(sockfd, recvline, MAXLINE) > 0)
        {
            fputs(recvline, stdout);
        }
        kill(getppid(), SIGTERM);
        exit(0);
    }

    while (fgets(sendline, MAXLINE, fp) != NULL)
    {
        writen(sockfd, sendline, strlen(sendline));
    }

    shutdown(sockfd, SHUT_WR);
    pause();
    return; //为了shell计算时间之用   time ./cli 127.0.0.1
    //shell计时是以父进程的结束为计时结束点
}

```
可以看到程序极大的简化了，因此推荐在实践中使用类似的做法取代nonblocking io的做法    

# 4. 一个简单的Web程序的影子 （客户端：非阻塞的connect）  

当我们把socket套接字设置为非阻塞时，在connect的时候，该套接字会立刻返回（注意：如果是本机进行connect也可能成功，这种情况需要处理），一般会返回 `EINPROGRESS` 之后我们添加该套接字到select中进行监听，如果connect完成之后，它会返回当前可读写的连接套接字  

tips：本示例操作的是tcp中的客户端（客户端通过connect连接服务端，一旦成功说明三次握手已经完成，有别于服务端accept之后标记三次握手完成，这一点需要注意！）   

代码太多，暂时不贴在此处   

# 5. accept的非阻塞（服务端：非阻塞的accept）  

有下面一种情况需要引起我们注意：   

1. 服务端编程的时候，使用select（或者其他多路复用机制）来监控 一个监听套接字（listening socket）   
2. 当这个监听套接字可用（客户端发起的三次握手完毕， select返回了）  
3. 假设这时候客户端突然发送 RST（可能是恶意的，也可能是程序写的有bug，或者就是某种特殊原因需要这么做）   
4. 正好服务端的accept还没来得及调用，于是就出现这样的情况：     
    正好要accept到这个连接被客户端rst了，一般来说这种情况内核的处理方式是（os-implement-dependent）每一个操作系统处理的不一样，不具备移植性   
    BSD的处理方式是这样的：它把这个rst的连接从已连接的队列中剔除掉，但是accept还是会选择已连接队列中下一个连接进行返回。如果此时正好没有连接了（也就是目前该服务端仅仅于这一个客户端在通信，但是这个客户端又rst了，这种情况下进程会阻塞在accept调用上    
    阻塞在accept上如果有新的连接到来，那么阻塞可以解除。但是一旦没有新的连接到来（或者在新的连接到来之前），那么期间该进程没办法处理其他描述符的请求了（也就是select失效了）

解决方案（分2步） ： 
1. 如果我们的监听套接字（从监听套接字就可以直到这仅仅用于服务端的编程，客户端编程没有这个问题）要被select进行托管，那么我们的listen socket要设置成nonblock的   
2. 在之后的accept的返回中，忽略掉2个错误（其中一个是EINTR）：
   （1）EWOULDBLOCK  [bsd]
    (2) ECONNABORTED [posix]
    (3) EPROTO [SRV4]
注意以上几个错误都是指同一个上面描述的错误，是由于不同的操作系统导致的不同返回值    
 + EINTR (由于信号到来的错误）   






















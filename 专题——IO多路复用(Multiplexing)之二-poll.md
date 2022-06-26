# 1. IO多路复用poll

poll一定程度上规避了select的缺点，它的原型

```
#include <poll.h>
int poll(struct pollfd *fds, nfds_t nfds, int timeout);

struct pollfd {
  int fd;
  short events;
  short revents;
};
```
参数1： fds是一个pollfd结构体的数组  
参数2： ndfs是fds数组的元素个数  
参数3： 超时时间，单位是 milliseconds（毫秒），如果设置-1表示永远等待，设置为0表示轮询一下，立刻返回  
  
tips：计时单位：millisecond = 毫秒10-3秒  microsecond微秒 = 10-6秒 nanosecond纳秒 = 10-9秒  


event和events中的事件枚举值：   

POLLIN：有数据过来可读   
POLLPRI： 类似于select中的exception（带外数据到来或者伪终端事件）  
POLLOUT： 可以写  
POLLRDHUP： socket对端关闭或者半双工的写关闭  
POLLERR： 出错（仅在revents中有效，在events中被忽略）  
POLLNVAL： 非法请求，仅在revents中有效（fd没有打开）  

# 2. poll相比较select的优势  

poll中把传入值（events）和传出值（revents）分开了（不像select那样使用value-result参数），这样做的好处是可以不用每次都重设参数，因为我们关心的events设置一次就够了，之后并不会被覆盖。另外poll还有一个优势是：poll支持的时间上限比select高，select支持上限是FD_SETSIZE，在Linux上定义为1024, 而poll使用的是数组，长度我们可以自己定义  

# 3. 重新修改之前的客户端和服务端版本，使用poll替代select 

客户端  


```
#include "utils.h"
#include <arpa/inet.h>
#include <errno.h>
#include <fcntl.h>
#include <poll.h>
#include <stdbool.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/socket.h>
#include <sys/types.h>
#include <unistd.h>

// modified to use poll

#define SERV_PORT 8899
#define LISTENQ 1024
#define MAXLINE 1024
#define FDNUM 2

int max(int fd1, int fd2)
{
    return fd1 > fd2 ? fd1 : fd2;
}

static void str_cli(FILE *fp, int sockfd)
{
    char buf[MAXLINE];
    fd_set rdset;
    bool stdio_eof = false;
    int n;

    struct pollfd pfds[2];

    // add socketfd
    struct pollfd sock;
    sock.events = POLLIN;
    sock.fd = sockfd;
    pfds[0] = sock;

    // add file fd
    struct pollfd file;
    file.events = POLLIN;
    file.fd = fileno(fp);
    pfds[1] = file;

    while (true)
    {
        int err = poll(pfds, 2, -1);
        if (err < 0)
        {
            perror("poll()");
            exit(1);
        }

        if (pfds[0].revents & (POLLIN | POLLERR))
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

        if (pfds[1].revents & (POLLIN | POLLERR))
        {
            if (0 == (n = read(fileno(fp), buf, MAXLINE)))
            {
                stdio_eof = true;
                shutdown(sockfd, SHUT_WR);
                pfds[1].fd = -1;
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

服务端  

```
#define SERV_PORT 8899
#define LISTENQ 1024
#define MAXLINE 1024
#define MAXFDS 1024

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

    struct pollfd fds[MAXFDS];

    struct pollfd lfd;
    lfd.fd = listenfd;
    lfd.events = POLL_IN;
    fds[0] = lfd;

    int maxClientValue = 0;

    //客户端的连接
    for (int i = 1; i < MAXFDS; i++)
        fds[i].fd = -1;

    while (true)
    {
        int nread = poll(fds, maxClientValue+1, -1);
        if (nread < 0)
        {
            perror("poll()");
            exit(1);
        }

        //有客户端连接请求
        if (fds[0].revents & POLLIN)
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

            int j;
            for (j = 1; j < MAXFDS; j++)
            {
                if (fds[j].fd == -1)
                {
                    fds[j].fd = connfd;
                    fds[j].events = POLLIN;
                    break;
                }
            }

            if (j == MAXFDS)
            {
                fprintf(stderr, "too many clinets\n");
                exit(1);
            }

            if (j > maxClientValue)
                maxClientValue = j;

            --nread;
            if (nread <= 0)
                continue;
        }

        for (int i = 1; i <= maxClientValue; i++)
        {
            if (fds[i].fd < 0)
                continue;

            if (fds[i].revents & (POLLIN | POLLERR))
            {
                ssize_t n;
                char buf[MAXLINE];

            again:
                if ((n = read(fds[i].fd, buf, MAXLINE)) > 0)
                {
                    writen(fds[i].fd, buf, n);
                }
                else if (n < 0)
                {
                    if (errno == EINTR)
                        goto again;
                    else
                    {
                        close(fds[i].fd);
                        fds[i].fd = -1;
                    }
                }
                else if (n == 0)
                {
                    close(fds[i].fd);
                    fds[i].fd = -1;
                }
            }
            --nread;
            if (nread <= 0)
                break;
        }
    }
}

```

# 4. ppoll的使用  

ppoll和poll的关系与pselect和select的关系类似，前者用于等待信号+描述符，而后者仅仅等待描述符  

```
#include <poll.h>
int ppoll(struct pollfd* fds, nfds_t nfds, const struct timespec *tmo_p, const sigset_t *sigmask);

```

ppoll的调用等价于原子操作的下面代码：  

```
sigset_t origmask;
int timeout;

timeout = (tmo_p == NULL) ? -1 :
                     (tmo_p->tv_sec * 1000 + tmo_p->tv_nsec / 1000000);
pthread_sigmask(SIG_SETMASK, &sigmask, &origmask);
ready = poll(&fds, nfds, timeout);
pthread_sigmask(SIG_SETMASK, &origmask, NULL);

```
tips： 另外一点区别是： 在poll中时间是一个整数，而ppoll中是一个结构体的指针，表示无限长时间等待的取值如下：  

- poll：设置timeout为负值即可（有一个宏 INFTIM）其实就是-1  
- ppoll：设置一个NULL指针即可 
































# 1. 简介

我们都清楚UDP是不可靠的数据报协议，由于它的不可靠性，因此在实际编码中相比较TCP需要做更多的处理（TCP许多处理机制已经在内核中帮我们实现了，应用层做到事情不多），比如典型的丢包问题： 当我们发送一个数据包给服务端之后，假设发送到包在传输途中丢失了，那么我们的UDP没有任何办法感知这个丢包，如果需要确认重传，那么我们需要给出一个从发送丢包到重传的时间间隔，于是涉及到UDP如何处理超时重传的内容。   

基本上有3种做法可以使用：   

（1）设置ALARM时钟，在时钟到期后如果未收到回复，那么可以进行相应的处理  

（2）使用select等多路复用机制，可以在这些函数中设置超时时长   

（3） 使用套接字提供的SO_RCVTIMEO和SO_SNDTIMEO 选项     


# 2. ALARM时钟法  

在使用alarm时钟方法的时候，有一些需要注意的点     

参考下面的程序，发现其中的问题   

```
void dg_cli(FILE *fp, int sockfd, const struct sockaddr *pservaddr, socklen_t servlen)
{
    const int on = true;
    setsockopt(sockfd, SOL_SOCKET, SO_BROADCAST, &on, sizeof(on));

    signal(SIGALRM, recvfrom_alarm);

    char sendline[MAXLINE];
    char recvline[MAXLINE + 1];

    while (fgets(sendline, MAXLINE, fp) != NULL)
    {
        sendto(sockfd, sendline, strlen(sendline), 0, pservaddr, servlen);
        alarm(5);

        while (true)
        {
            struct sockaddr_in raddr;
            socklen_t raddr_len = sizeof(raddr);
            int n = recvfrom(sockfd, recvline, MAXLINE, 0, &raddr, &raddr_len);
            if (n < 0)
            {
                if (errno == EINTR)
                    break;
                else
                    fprintf(stderr, "recvfrom error\n");
            }
            else
            {
                recvline[n] = 0;

                char raddr_str[INET_ADDRSTRLEN];
                inet_ntop(AF_INET, (void *)&raddr.sin_addr, raddr_str, INET_ADDRSTRLEN);
                printf("from %s: %s", raddr_str, recvline);
            }
        }
    }
}

```

分析：我们使用alarm的目的是让进程的recvfrom调用可以被ALARM信号打断，但是事实上可能存在一种情况，我们的信号先于recvfrom调用到期了（可能是由于负载过重等原因，虽然一般难以发生，但是确实是有可能存在的情形），假设我们后续再也收不到数据了，会导致我们永远阻塞在recvfrom，并未起到ALARM使用的初衷    

## 2.1 解决方案尝试【不正确的方案】 

以下是一种企图解决的修改：在recvfrom前后调用信号屏蔽函数 sigprocmask，企图在recvfrom执行之前不阻塞alarm信号，在其调用之后阻塞alarm信号（想法是让alarm信号仅用于对recvfrom起作用），但是该修改还是会导致错误，因为也会有一个小的窗口期当recvfrom返回后和调用sigprocmask(BLOCK)之间发生alarm信号，这样还是有问题   

## 2.2 解决方案1【使用pselect】

```
void dg_cli(FILE *fp, int sockfd, const struct sockaddr *pservaddr, socklen_t servlen)
{
    const int on = true;
    setsockopt(sockfd, SOL_SOCKET, SO_BROADCAST, &on, sizeof(on));

    char sendline[MAXLINE];
    char recvline[MAXLINE + 1];

    fd_set rset;
    sigset_t sigset_alrm, sigset_empty;

    FD_ZERO(&rset);
    sigemptyset(&sigset_empty);
    sigemptyset(&sigset_alrm);
    sigaddset(&sigset_alrm, SIGALRM);

    signal(SIGALRM, recvfrom_alarm);

    while (fgets(sendline, MAXLINE, fp) != NULL)
    {
        sendto(sockfd, sendline, strlen(sendline), 0, pservaddr, servlen);

        sigprocmask(SIG_BLOCK, &sigset_alrm, NULL);
        alarm(5);

        while (true)
        {
            FD_SET(sockfd, &rset);

            int n = pselect(sockfd + 1, &rset, NULL, NULL, NULL, &sigset_empty);
            if (n < 0)
            {
                if (errno == EINTR)
                    break;
                else
                    fprintf(stderr, "pselect error\n");
            }
            else if (n != 1)
            {
                fprintf(stderr, "pseelct error: returned %d\n", n);
            }

            struct sockaddr_in raddr;
            socklen_t raddr_len = sizeof(raddr);
            n = recvfrom(sockfd, recvline, MAXLINE, 0, &raddr, &raddr_len);
            recvline[n] = 0;

            char raddr_str[INET_ADDRSTRLEN];
            inet_ntop(AF_INET, (void *)&raddr.sin_addr, raddr_str, INET_ADDRSTRLEN);
            printf("from %s: %s", raddr_str, recvline);
        }
    }
}

```

## 2.3 解决方案2 【使用sigsetjmp和siglongjmp】

```
static sigjmp_buf jmpbuf;

static void recvfrom_alarm(int no)
{
    siglongjmp(jmpbuf, 1);
}

void dg_cli(FILE *fp, int sockfd, const struct sockaddr *pservaddr, socklen_t servlen)
{
    const int on = true;
    setsockopt(sockfd, SOL_SOCKET, SO_BROADCAST, &on, sizeof(on));

    signal(SIGALRM, recvfrom_alarm);

    char sendline[MAXLINE];
    char recvline[MAXLINE + 1];

    while (fgets(sendline, MAXLINE, fp) != NULL)
    {
        sendto(sockfd, sendline, strlen(sendline), 0, pservaddr, servlen);
        alarm(5);

        while (true)
        {
            if (sigsetjmp(jmpbuf, 1) != 0)
                break;

            struct sockaddr_in raddr;
            socklen_t raddr_len = sizeof(raddr);
            int n = recvfrom(sockfd, recvline, MAXLINE, 0, &raddr, &raddr_len);
            if (n < 0)
            {
                if (errno == EINTR)
                    break;
                else
                    fprintf(stderr, "recvfrom error\n");
            }
            else
            {
                recvline[n] = 0;

                char raddr_str[INET_ADDRSTRLEN];
                inet_ntop(AF_INET, (void *)&raddr.sin_addr, raddr_str, INET_ADDRSTRLEN);
                printf("from %s: %s", raddr_str, recvline);
            }
        }
    }
}
```
需要注意的地方：其实在alarm使用过程中可能有这样一种情况？ alarm还没来得及调用它之后的语句便超时了，这种情况下我们需要再使用一个全局的变量跟踪一下这个timer是否已经超时了（参考unp一书中20.5.3sigsetjmp和siglongjmp里面的20-9下面的注释）  

## 2.4 解决方案3 【使用IPC方法：比如管道】  

最后一种解决方案是采用IPC的机制来处理，比如采用管道  

全局变量的简单判断可能会导致竞争状态，但是使用管道配合select则可以做到消除竞争状态的全局判断


```
#define MAXLINE 1024
static int pipefd[2];

static void recvfrom_alarm(int no)
{
    write(pipefd[1], "", 1);
    return;
}

void dg_cli(FILE *fp, int sockfd, const struct sockaddr *pservaddr, socklen_t servlen)
{
    const int on = true;
    setsockopt(sockfd, SOL_SOCKET, SO_BROADCAST, &on, sizeof(on));

    char sendline[MAXLINE];
    char recvline[MAXLINE + 1];

    pipe(pipefd);
    int maxfdp1 = max(sockfd, pipefd[0]) + 1;

    fd_set rset;
    FD_ZERO(&rset);

    signal(SIGALRM, recvfrom_alarm);

    while (fgets(sendline, MAXLINE, fp) != NULL)
    {
        sendto(sockfd, sendline, strlen(sendline), 0, pservaddr, servlen);
        alarm(5);

        while (true)
        {
            FD_SET(sockfd, &rset);
            FD_SET(pipefd[0], &rset);

            int n;
            if ((n = select(maxfdp1, &rset, NULL, NULL, NULL)) < 0)
            {
                if (errno == EINTR)
                    continue;
                else
                {
                    fprintf(stderr, "error select\n");
                }
            }

            if (FD_ISSET(sockfd, &rset))
            {
                struct sockaddr_in raddr;
                socklen_t raddr_len = sizeof(raddr);
                n = recvfrom(sockfd, recvline, MAXLINE, 0, &raddr, &raddr_len);

                recvline[n] = 0;
                char raddr_str[INET_ADDRSTRLEN];
                inet_ntop(AF_INET, (void *)&raddr.sin_addr, raddr_str, INET_ADDRSTRLEN);
                printf("from %s: %s", raddr_str, recvline);
            }

            if (FD_ISSET(pipefd[0], &rset))
            {
                read(pipefd[0], &n, 1);
                break;
            }
        }
    }
}
```
管道的可读，标志着我们信号已到了，因此可以安全的break   



















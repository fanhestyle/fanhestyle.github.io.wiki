# 1. 简介

静态进程池可以提供NUM个进程池

```
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/socket.h>
#include <arpa/inet.h>
#include <sys/wait.h>
#include <time.h>

#define PROCNUM 4
#define BUF_SIZE 1024
#define FMT_STAMP "%lld\r\n"
#define SERVERPORT 8899
#define LISTENQ 1024

static void server_job(int fd)
{
    int len;
    char buf[BUF_SIZE];

    len = sprintf(buf, FMT_STAMP, (long long)time(NULL));

    if (send(fd, buf, len, 0) < 0)
    {
        perror("send()");
        exit(1);
    }
}

static void server_loop(int fd)
{
    struct sockaddr_in raddr;
    socklen_t raddr_len = sizeof(raddr);

    while (1)
    {
        int newfd = accept(fd, (struct sockaddr *)&raddr, &raddr_len);
        if (newfd < 0)
        {
            perror("accept()");
            exit(1);
        }

        char ipstr[INET_ADDRSTRLEN];
        inet_ntop(AF_INET, &raddr.sin_addr, ipstr, INET_ADDRSTRLEN);
        printf("[%d] Client from: %s:%d\n", getpid(), ipstr, ntohs(raddr.sin_port));

        server_job(newfd);
        close(newfd);
    }
    close(fd);
    exit(0);
}

int main()
{
    int sockfd;
    pid_t pid;
    struct sockaddr_in laddr;

    sockfd = socket(AF_INET, SOCK_STREAM, 0);
    if (sockfd < 0)
    {
        perror("socket()");
        exit(1);
    }

    int val = 1;
    setsockopt(sockfd, SOL_SOCKET, SO_REUSEADDR, &val, sizeof(val));

    laddr.sin_family = AF_INET;
    laddr.sin_port = htons(SERVERPORT);
    inet_pton(AF_INET, "0.0.0.0", &laddr.sin_addr);

    if (bind(sockfd, (void *)&laddr, sizeof(laddr)) < 0)
    {
        perror("bind()");
        exit(1);
    }

    if (listen(sockfd, LISTENQ) < 0)
    {
        perror("listen()");
        exit(1);
    }

    for (int i = 0; i < PROCNUM; i++)
    {
        pid_t pid = fork();

        if (pid < 0)
        {
            perror("fork()");
            exit(1);
        }

        if (pid == 0)
        {
            server_loop(sockfd);
            exit(0);
        }
    }

    for (int i = 0; i < PROCNUM; i++)
        wait(NULL);

    close(sockfd);

    exit(0);
}

```



# 1. 简介 

在本机进行IPC通信的时候，除了传统的一些IPC手段（比如管道、FIFO、共享内存、消息队列、信号量列表）还有一种类似于socket的方式，就是本文要介绍的 Unix Domain Protocols（也称Unix Domain Socket）   

优势：    

1. 效率比使用Socket传输更高（局限性是只能用于同一台机器中）  
2. 可以在不同的进程中传递文件描述符  
3. 可以传递客户端的认证（UID、GID），提供更好的安全性检查   

# 2. UDS的结构  

在ipv4中使用 sockaddr_in， 在ipv6中使用 sockaddr_in6, uds使用的结构如下：

```
struct sockaddr_un {
   sa_family_t  sun_family;   // AF_UNIX(或者AF_LOCAL)
   char  sun_path[104];
};
```

# 3. 创建socket  

基本上和创建tcpip中的socket类似，但是uds的socket使用的是一个文件系统中的文件，以下程序创建了一个uds套接字  

```
#include <stdio.h>
#include <stdlib.h>
#include <sys/socket.h>
#include <string.h>
#include <sys/un.h>
#include <unistd.h>


int main(int argc, char **argv)
{
    int sockfd;
    socklen_t  len;
    struct sockaddr_un  addr1, addr2;

    if(argc != 2)
    {
        fprintf(stderr, "usage: %s <pathname>\n", argv[0]);
        exit(1);
    }

    sockfd = socket(AF_LOCAL,SOCK_STREAM,0);
    unlink(argv[1]);

    bzero(&addr1,sizeof(addr1));
    addr1.sun_family = AF_LOCAL;
    strncpy(addr1.sun_path, argv[1], sizeof(addr1.sun_path)-1);
    int err = bind(sockfd, (void*)&addr1, SUN_LEN(&addr1));
    if(err < 0){
        perror("bind()");
        exit(1);
    }

    len = sizeof(addr2);
    getsockname(sockfd,(void*)&addr2, &len);
    printf("bound name = %s, returned len = %d\n", addr2.sun_path, len);

    exit(0);
}
```

# 4. 创建匿名套接字  

另外一种创建套接字的方式是创建匿名的套接字（有点类似于创建管道的感觉），使用的系统调用是 socketpair  

```
#include <sys/socket.h>
int socketpair(int family, int type, int protocol, int sockfd[2]);
```
一个简单的使用例子  

```
#include <stdio.h>
#include <stdlib.h>
#include <sys/socket.h>
#include <sys/types.h>
#include <unistd.h>
#include <fcntl.h>

#define DATA1 "In Xanadu, did Kublai Khan..."
#define DATA2 "A stately pleasure dome decree..."

int main()
{
    int sockets[2], child;
    char buf[1024];
    if (socketpair(AF_UNIX, SOCK_STREAM, 0, sockets) < 0)
    {
        perror("opening stream socket pair");
        exit(1);
    }
    if ((child = fork()) == -1)
        perror("fork");
    else if (child)
    { /* This is the parent. */
        close(sockets[0]);
        if (read(sockets[1], buf, 1024) < 0)
            perror("reading stream message");
        printf("-->%s\n", buf);
        if (write(sockets[1], DATA2, sizeof(DATA2)) < 0)
            perror("writing stream message");
        close(sockets[1]);
    }
    else
    { /* This is the child. */
        close(sockets[1]);
        if (write(sockets[0], DATA1, sizeof(DATA1)) < 0)
            perror("writing stream message");
        if (read(sockets[0], buf, 1024) < 0)
            perror("reading stream message");
        printf("-->%s\n", buf);
        close(sockets[0]);
    }
}
```


# 5. UDS套接字的一些要求  
1. 套接字路径必须使用绝对路径  
2. 连接套接字的时候（connect调用），套接字必须是打开的并且必须类型相同（DGRAM、STRAM）  
3. 如果流式套接字的监听队列满了，那么会直接返回ECONNREFUSED,而不是像tcp那样丢弃客户端的连接  

# 6. UDS的TCP编程  

以echo程序为例，编写使用UDS进行流式套接字编程的方法  

客户端 
 
```
#define UNIXSTR_PATH "/tmp/socks"
#define MAXLINE 1024

void str_cli(FILE *fp, int sockfd)
{
    char sendline[MAXLINE], recvline[MAXLINE];

    while (fgets(sendline, MAXLINE, fp) != NULL)
    {

        writen(sockfd, sendline, strlen(sendline));

        if (readline(sockfd, recvline, MAXLINE) == 0)
        {

            fprintf(stderr, "str_cli: server terminated prematurely\n");
            exit(1);
        }

        fputs(recvline, stdout);
    }
}

int main(int argc, char **argv)
{
    int sockfd = socket(AF_LOCAL, SOCK_STREAM, 0);

    struct sockaddr_un servaddr;
    bzero(&servaddr, sizeof(servaddr));
    servaddr.sun_family = AF_LOCAL;
    strcpy(servaddr.sun_path, UNIXSTR_PATH);

    int err = connect(sockfd, (void *)&servaddr, sizeof(servaddr));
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
#define UNIXSTR_PATH "/tmp/socks"
#define LISTENQ 1024
#define MAXLINE 1024

typedef void(Sigfunc)(int no);

void str_echo(int sockfd)
{
    ssize_t n;
    char buf[MAXLINE];

again:
    while ((n = read(sockfd, buf, MAXLINE)) > 0)
        writen(sockfd, buf, n);
    // send(sockfd,buf,n,MSG_WAITALL);

    if (n < 0 && errno == EINTR)
        goto again;
    else if (n < 0)
    {
        perror("read()");
        exit(1);
    }
}

static void sig_chld_handler(int no)
{
    pid_t pid;
    int stat;

    while ((pid = waitpid(-1, &stat, WNOHANG)) > 0)
    {
        printf("child %d termintate\n", pid);
    }
    return;
}

int main(int argc, char **argv)
{
    int listenfd, connfd;
    pid_t childpid;

    listenfd = socket(AF_LOCAL, SOCK_STREAM, 0);
    if (listenfd < 0)
    {
        perror("socket()");
        exit(1);
    }

    unlink(UNIXSTR_PATH);

    struct sockaddr_un servaddr, cliaddr;

    bzero(&servaddr, sizeof(servaddr));
    servaddr.sun_family = AF_LOCAL;
    strcpy(servaddr.sun_path, UNIXSTR_PATH);

    int err = bind(listenfd, (void *)&servaddr, sizeof(servaddr));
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

    signal(SIGCHLD, sig_chld_handler);

    while (true)
    {
        socklen_t clilen = sizeof(cliaddr);
        if ((connfd = accept(listenfd, (void *)&cliaddr, &clilen)) < 0)
        {

            if (errno == EINTR)
                continue;
            else
            {
                perror("accept()");
                close(connfd);
            }
        }

        if ((childpid = fork()) == 0)
        {
            close(listenfd);
            str_echo(connfd);
            exit(0);
        }
        close(connfd);
    }
}

```


# 7. UDS的UDP编程  

客户端 

```
#define UNIXSTR_PATH "/tmp/socksudp"
#define MAXLINE 1024
#define BUFF_SIZE 1024

static void dg_cli(FILE *fp, int sockfd, struct sockaddr *paddr, socklen_t paddr_len)
{
    int n;
    char buf[BUFF_SIZE];
    char recv[BUFF_SIZE + 1];

    int err = connect(sockfd, paddr, paddr_len);
    if (err < 0)
    {
        perror("connect()");
        exit(1);
    }

    while (NULL != fgets(buf, BUFF_SIZE, fp))
    {
        n = write(sockfd, buf, strlen(buf));
        if (n < 0)
        {
            perror("write()");
            exit(1);
        }
        n = read(sockfd, recv, BUFF_SIZE);
        if (n < 0)
        {
            perror("read()");
            exit(1);
        }
        recv[n] = '\0';
        fputs(recv, stdout);
    }
}

int main()

{
    int fd = socket(AF_LOCAL, SOCK_DGRAM, 0);
    if (fd < 0)
    {
        perror("socket()");
        exit(1);
    }

    struct sockaddr_un cliaddr, servaddr;
    bzero(&cliaddr, sizeof(cliaddr));
    cliaddr.sun_family = AF_LOCAL;
    strcpy(cliaddr.sun_path, tmpnam(NULL));

    int err = bind(fd, (void *)&cliaddr, sizeof(cliaddr));
    if (err < 0)
    {
        perror("bind()");
        exit(0);
    }

    bzero(&servaddr, sizeof(servaddr));
    servaddr.sun_family = AF_LOCAL;
    strcpy(servaddr.sun_path, UNIXSTR_PATH);

    dg_cli(stdin, fd, (struct sockaddr *)&servaddr, sizeof(servaddr));

    exit(0);
}
```

**注意！！！** :客户端需要进行绑定（这是和UDP中不相同的地方）   


服务端   

```
#define UNIXSTR_PATH "/tmp/socksudp"
#define MAXLINE 1024

static void dg_echo(int sockfd, struct sockaddr *cliaddr, socklen_t clilen)
{
    int n;
    char buf[MAXLINE];
    socklen_t socklen = clilen;

    for (;;)
    {
        n = recvfrom(sockfd, buf, MAXLINE, 0, cliaddr, &socklen);
        if (n < 0)
        {
            perror("recvfrom()");
            exit(1);
        }
        int err = sendto(sockfd, buf, n, 0, cliaddr, socklen);
        if (err < 0)
        {
            perror("sendto()");
            exit(1);
        }
    }
}

int main()
{
    int sockfd = socket(AF_LOCAL, SOCK_DGRAM, 0);
    struct sockaddr_un servaddr, cliaddr;

    unlink(UNIXSTR_PATH);
    bzero(&servaddr, sizeof(servaddr));
    servaddr.sun_family = AF_LOCAL;
    strcpy(servaddr.sun_path, UNIXSTR_PATH);

    bind(sockfd, (void *)&servaddr, sizeof(servaddr));

    dg_echo(sockfd, (struct sockaddr *)&cliaddr, sizeof(cliaddr));
}

```

# 8. 进程间传递文件描述符  

首先我们要清楚：发送文件描述符可不是简单的发送一个描述符的整数值，而是需要在接收到进程创建文件描述符，并且让文件描述符指向内存中的文件结构  

另外为什么需要进程间传递文件描述符？ 一个典型的应用场景是A程序没有权限打开一个文件file，但是B程序可以，于是我们让A程序通过和B程序进行通信，让B去打开file之后，把file的文件描述符传回给A,这样A就可以读写file了，这样我们可以在A程序的一侧做一些权限的管理等功能，扩展Linux传统的权限验证机制    


1. 可以在parent进程中打开文件，fork之后，文件描述符被复制到child进程中   
2. 使用UDS进行传递（sendmsg）   

本文重点讲述如何使用UDS进行文件描述符的传递（不需要进程间有关系，任意两个进程之间都可以）   

示例程序： 实现一个类似于cat的命令，可以将一个文件中的内容打印在标准输出上   

为了演示传递file descriptor我们不是直接用open打开一个文件，得到它的描述符，然后直接read并write到stdout上，而是fork一个子进程，在子进程中打开文件，把文件描述符传递给父进程，父进程再read并write到stdout上，也就是绕一圈，不用自己打开文件，而是交由子进程打开（示例程序中子进程使用一个独立的可执行文件，父进程fork之后exec运行这个子进程）  
  

单独的子进程程序：  

```
#include <arpa/inet.h>
#include <errno.h>
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include <sys/socket.h>
#include <sys/un.h>
#include <sys/wait.h>
#include <unistd.h>

static ssize_t write_fd(int fd, void *ptr, size_t nbytes, int sendfd)
{
    struct msghdr msg;
    struct iovec iov[1];

    union {
        struct cmsghdr cm;
        char control[CMSG_SPACE(sizeof(int))];
    } control_un;

    struct cmsghdr *cmptr;

    msg.msg_control = control_un.control;
    msg.msg_controllen = sizeof(control_un.control);

    cmptr = CMSG_FIRSTHDR(&msg);
    cmptr->cmsg_len = CMSG_LEN(sizeof(int));
    cmptr->cmsg_level = SOL_SOCKET;
    cmptr->cmsg_type = SCM_RIGHTS;
    *((int *)CMSG_DATA(cmptr)) = sendfd;

    msg.msg_name = NULL;
    msg.msg_namelen = 0;

    iov[0].iov_base = ptr;
    iov[0].iov_len = nbytes;
    msg.msg_iov = iov;
    msg.msg_iovlen = 1;

    return (sendmsg(fd, &msg, 0));
}

int main(int argc, char **argv)
{
    int fd;
    if (argc != 4)
    {
        fprintf(stderr, "usage: %s <sockfd#> <filename> <mode>\n", argv[0]);
        exit(1);
    }

    if ((fd = open(argv[2], atoi(argv[3]))) < 0)
    {
        exit((errno > 0) ? errno : 255);
    }

    if (write_fd(atoi(argv[1]), "", 1, fd) < 0)
    {
        exit((errno > 0) ? errno : 255);
    }

    exit(0);
}
```

父进程的代码   

```
#include <arpa/inet.h>
#include <errno.h>
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include <sys/socket.h>
#include <sys/un.h>
#include <sys/wait.h>
#include <unistd.h>

#define BUFFSIZE 1024

ssize_t read_fd(int fd, void *ptr, size_t nbytes, int *recvfd)
{
    struct msghdr msg;
    struct iovec iov[1];
    ssize_t n;

    union {
        struct cmsghdr cm;
        char control[CMSG_SPACE(sizeof(int))];
    } control_un;

    struct cmsghdr *cmptr;

    msg.msg_control = control_un.control;
    msg.msg_controllen = sizeof(control_un.control);
    msg.msg_name = NULL;
    msg.msg_namelen = 0;

    iov[0].iov_base = ptr;
    iov[0].iov_len = nbytes;
    msg.msg_iov = iov;
    msg.msg_iovlen = 1;

    if ((n = recvmsg(fd, &msg, 0)) <= 0)
    {
        return n;
    }

    if ((cmptr = CMSG_FIRSTHDR(&msg)) != NULL && cmptr->cmsg_len == CMSG_LEN(sizeof(int)))
    {
        if (cmptr->cmsg_level != SOL_SOCKET)
        {
            fprintf(stderr, "control level != SOL_SOCKET");
            exit(1);
        }

        if (cmptr->cmsg_type != SCM_RIGHTS)
        {
            fprintf(stderr, "control type !=  SCM_RIGHTS\n");
            exit(1);
        }

        *recvfd = *((int *)CMSG_DATA(cmptr));
    }
    else
        *recvfd = -1;

    return n;
}

int my_open(const char *pathname, int mode)
{
    int fd, sockfd[2], status;

    pid_t childpid;
    char c, argsockfd[10], argmode[10];

    socketpair(AF_LOCAL, SOCK_STREAM, 0, sockfd);

    if ((childpid = fork()) == 0)
    {
        close(sockfd[0]);
        snprintf(argsockfd, sizeof(argsockfd), "%d", sockfd[1]);
        snprintf(argmode, sizeof(argmode), "%d", mode);
        execl("./openfile", "openfile", argsockfd, pathname, argmode, (char *)NULL);
        perror("execl error");
        exit(1);
    }
    close(sockfd[1]);
    waitpid(childpid, &status, 0);

    if (WIFEXITED(status) == 0)
    {
        fprintf(stderr, "child did not terminate\n");
        exit(1);
    }

    if ((status = WEXITSTATUS(status)) == 0)
    {
        read_fd(sockfd[0], &c, 1, &fd);
    }
    else
    {
        errno = status;
        fd = -1;
    }

    close(sockfd[0]);
    return (fd);
}

int main(int argc, char **argv)
{
    int fd, n;
    char buff[BUFFSIZE];

    if (argc != 2)
    {
        fprintf(stderr, "usage: %s <pathname>\n", argv[0]);
        exit(1);
    }

    if ((fd = my_open(argv[1], O_RDONLY)) < 0)
    {
        fprintf(stderr, "cannot open %s\n", argv[1]);
    }

    while ((n = read(fd, buff, BUFFSIZE)) > 0)
    {
        write(STDOUT_FILENO, buff, n);
    }

    exit(0);
}
```

# 9. 传递进程间的权限

某些时候我们在客户端进程访问服务端的时候，服务端根据客户端的权限来执行一些动作，那么我们可否把客户端进程的UID、GID等权限传递给服务端呢？ 是可以通过传递ancillary数据的方式做到这一点，在UNP一书中使用的是Freebsd的例子，这个例子使用的结构体是

```
struct cmsgcred {
    pid_t   cmcred_pid;          /* PID of sending process */
    uid_t   cmcred_uid;          /* real UID of sending process */
    uid_t   cmcred_euid;         /* effective UID of sending process */
    gid_t   cmcred_gid;          /* real GID of sending process */
    short   cmcred_ngroups;      /* number or groups */
    gid_t   cmcred_groups[CMGROUP_MAX];     /* groups */
};
```
在Linux中没有这个结构，但是Linux也提供了类似的功能，使用

```
struct ucred {
    pid_t pid;    /* process ID of the sending process */
    uid_t uid;    /* user ID of the sending process */
    gid_t gid;    /* group ID of the sending process */
};
```
方式也是类似的，由于书本中的例子无法在Linux上编译，先暂时跳过这个例子 

参考：[Identify program that connects to a Unix Domain Socket](https://stackoverflow.com/questions/8104904/identify-program-that-connects-to-a-unix-domain-socket)








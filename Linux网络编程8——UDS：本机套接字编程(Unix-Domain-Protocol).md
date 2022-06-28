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

# 5. UDS套接字的一些要求  
1. 套接字路径必须使用绝对路径  
2. 连接套接字的时候（connect调用），套接字必须是打开的并且必须类型相同（DGRAM、STRAM）  
3. 如果流式套接字的监听队列满了，那么会直接返回ECONNREFUSED,而不是像tcp那样丢弃客户端的连接  

# 6. UDS的TCP编程  

以echo程序为例，编写使用UDS进行流式套接字编程的方法  

客户端 
 
```

```


服务端  

```

```


# 7. UDS的UDP编程  










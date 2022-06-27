# 1. 简介

本文讨论另一个非常重要的协议UDP的基本编程做法， 涉及到的内容包括：  
1. sendto和recvfrom  
2. udp中connect的语义  
3. 异步出错的处理  

# 2. 基本的UDP编码 

基本上UDP不需要像TCP那样麻烦，直接socket创建完之后就可以发数据包了，使用的是两个函数 recvfrom和sendto

```
#include <sys/types.h>
#include <sys/socket.h>

       ssize_t recvfrom(int sockfd, void *buf, size_t len, int flags,
                        struct sockaddr *src_addr, socklen_t *addrlen);

       ssize_t sendto(int sockfd, const void *buf, size_t len, int flags,
                      const struct sockaddr *dest_addr, socklen_t addrlen);

```
客户端  

```
#define SERV_PORT 8899
#define BUFF_SIZE 1024

static void dg_cli(FILE *fp, int sockfd, struct sockaddr *paddr, socklen_t paddr_len)
{
    int n;
    char buf[BUFF_SIZE];
    char recv[BUFF_SIZE + 1];

    while (NULL != fgets(buf, BUFF_SIZE, fp))
    {
        n = sendto(sockfd, buf, strlen(buf), 0, paddr, paddr_len);
        if (n < 0)
        {
            perror("sendto()");
            exit(1);
        }
        n = recvfrom(sockfd, recv, BUFF_SIZE, 0, NULL, NULL);
        if (n < 0)
        {
            perror("recvfrom()");
            exit(1);
        }
        recv[n] = '\0';
        fputs(recv, stdout);
    }
}

int main(int argc, char **argv)
{
    if (argc != 2)
    {
        fprintf(stderr, "usage: %s <IPaddress>\n",argv[0]);
        exit(1);
    }

    int sockfd = socket(AF_INET, SOCK_DGRAM, 0);
    if (sockfd < 0)
    {
        perror("socket()");
        exit(1);
    }

    struct sockaddr_in servaddr;
    bzero(&servaddr, sizeof(servaddr));
    servaddr.sin_family = AF_INET;
    servaddr.sin_port = htons(SERV_PORT);
    int err = inet_pton(AF_INET, argv[1], (void *)&servaddr.sin_addr);
    if (err < 0)
    {
        perror("inet_pton()");
        exit(1);
    }
    dg_cli(stdin, sockfd, (struct sockaddr *)&servaddr, sizeof(servaddr));
}

```

服务端 

```
#define SERV_PORT 8899
#define BUFF_SIZE 1024

static void dg_echo(int sockfd, struct sockaddr *cliaddr, socklen_t len)
{
    int n;
    char buf[BUFF_SIZE];
    socklen_t socklen = len;

    for (;;)
    {
        n = recvfrom(sockfd, buf, BUFF_SIZE, 0, cliaddr, &socklen);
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
    int sockfd;
    struct sockaddr_in servaddr, cliaddr;
    socklen_t clilen;

    sockfd = socket(AF_INET, SOCK_DGRAM, 0);
    if (sockfd < 0)
    {
        perror("socket()");
        exit(1);
    }

    bzero(&servaddr, sizeof(servaddr));
    servaddr.sin_family = AF_INET;
    servaddr.sin_port = htons(SERV_PORT);
    servaddr.sin_addr.s_addr = htonl(INADDR_ANY);

    int err = bind(sockfd, (struct sockaddr *)&servaddr, sizeof(servaddr));

    dg_echo(sockfd, (struct sockaddr *)&cliaddr, sizeof(cliaddr));
}

```


# 3. UDP的不可靠性  

## 3.1 不可靠情况1

目前的程序有严重的缺陷   

1. 客户端发送到包如果丢失，那么客户端永远被block在recvfrom调用  
3. 客户端发送到包到达服务器，服务器回到包丢失，那么客户端也是会block   

解决方案1： 可以为每个调用添加一个超时设置   

## 3.2 不可靠情况2

我们的客户端可以接受任何机器发出的数据包，这样会造成一个安全隐患。如何做呢？ 一种办法是：我们用recvfrom获取到server端传回的sockaddr结构体，并比较结构体的长度和结构体的内容（可以使用mmcpy逐一字节比较），如果都相同那么就认为是服务端发过来的。   

一般情况下这么做是可行的，但是如果服务端是多宿的（有多个网络接口），那么可能有这样一种情况，服务端收包的接口和发包的接口不一样（这个虽然罕见，但是确实是允许的），这种情况下我们客户端比较就会丢失真正服务端发过来的回复   

解决方案1： 获取到服务端的sockaddr之后，反向查询DNS，通过获取主机名来做相等比较（个人感觉会比较慢，毕竟每次都要查逆向的dns）  
解决方案2： 在服务端开发的时候，为每一个接口创建一个套接字，并使用select(poll\epoll)等监听那个socket有客户端的包过来，这时候回复的时候一定会用和客户端发过来相同的接口发出，这样客户端的判断就有效了   


## 3.3 不可靠情况3  

甚至客户端发包到一个随意填写的ip地址，那么也会导致客户端被永远block  
我们写下一个未开启udp服务的主机名，当我们运行程序时，发包情况如下：   

![截图 2022-06-27 17-31-21](https://user-images.githubusercontent.com/7200719/175908210-2fa8d9d2-5856-468b-8749-6f93e421577c.png)

我们发出UDP的包，之后出现了一个ICMP的包，告知我们端口无效  
尽管有这个错误的存在，我们的客户端程序还是阻塞了。原因在于我们“非connect的UDP套接字不接收任何异步错误” （异步错误的概念是这样的：我们的sendto已经成功返回了，但是出错是在之后）  

解决方案： 对udp套接字进行connect，这样它就可以接收到异步的错误   


# 4. 对UDP进行connect设置

UDP的connect其实并没有做太多的事情（肯定不像tcp那样做三次握手等复杂的动作），它仅仅是检测一下ICMP的一些错误，另外它记录一下发送到对端（服务端）的服务器IP和端口，connected UDP 和 非connected UDP的区别在于：  

1. 我们可以使用write去写了（因为已经记录了连接对面服务器端ip和端口了）   
2. 我们可以使用read去读了（因为已经记录了对面的ip和端口）  
3. 我们可以接收到异步错误了   

tips: 如果对一个未connect的UDP调用write去写会发生错误，返回ENOTCONN， 另外对于未CONNECT的UDP套接字调用sendto的时候，在BSD的socket实现内部其实也是先connect再断开connect这样来处理的    

# 5. 使用connect改进之后的程序  

相对于之前改变不多，主要有2处：  
1. 添加了connect调用   
2. 原来的recvfrom和sendto修改为read和write  

```
static void dg_cli(FILE *fp, int sockfd, struct sockaddr *paddr, socklen_t paddr_len)
{
    int n;
    char buf[BUFF_SIZE];
    char recv[BUFF_SIZE + 1];

    int err = connect(sockfd,paddr,paddr_len);
    if(err < 0){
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
```

tips: connect还有一个副作用：当我们connect一个远端的ip地址和端口时，我们本地的UDP的ip地址会查询路由表中和远程connect的ip相连的路由（如果客户端有多个网络接口的话，那么客户端发送UDP的本地ip地址也就确定了）   















 













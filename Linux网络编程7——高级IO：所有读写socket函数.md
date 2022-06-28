# 1. 简介

本节介绍所有对于socket进行读写的函数，目前我们已经学习过的读写函数有：

- read 和 recvfrom （读）   
- write 和 sendto  （写）

本节涉及到下面的更多读写函数，包括：   

- send sendto sendmsg writev pwritev    
- recv recvfrom recvmsg  readv  preadv  

# 2. 为读写IO设置超时   

之前我们有了解到在UDP中，如果发送到数据没有被服务器接收到，那么会导致进程一直阻塞在等待服务器回复调用上。我们提出一种解决方案是为读写操作设置超时，超时设置的手法有3种：  

## 2.1 使用ALARM计时器

我们可以在每次读写之前设置alarm，并且设置alarm的信号捕获函数，alarm时钟到了之后会导致被阻塞的调用打断，通过判断返回值是否是EINTR来确定读写超时   

```
static void sig_alrm(int no)
{
    return;
}

static void dg_cli(FILE *fp, int sockfd, struct sockaddr *paddr, socklen_t paddr_len)
{
    int n;
    char buf[BUFF_SIZE];
    char recv[BUFF_SIZE + 1];

    signal(SIGALRM, sig_alrm);

    while (NULL != fgets(buf, BUFF_SIZE, fp))
    {
        n = sendto(sockfd, buf, strlen(buf), 0, paddr, paddr_len);
        if (n < 0)
        {
            perror("sendto()");
            exit(1);
        }
        alarm(5);
        n = recvfrom(sockfd, recv, BUFF_SIZE, 0, NULL, NULL);
        if (n < 0)
        {
            if (errno == EINTR)
            {
                fprintf(stderr, "socket timeout\n");
            }
            perror("recvfrom()");
            exit(1);
        }
        else
        {
            alarm(0);
            recv[n] = '\0';
            fputs(recv, stdout);
        }
    }
}

```
## 2.2 使用select封装描述符  

select可以监听文件描述符，并且同时设置超时设置  

```
int readable_timeo(int fd, int sec)
{
    fd_set rset;
    struct timeval tv;
    FD_ZERO(&rset);
    FD_SET(fd,&rset);

    tv.tv_sec = sec;
    tv.tv_usec = 0;

    return (select(fd+1, &rset, NULL, NULL, &tv));
}
```
## 2.3 使用套接字的SO_RCVTIMEOUT和SO_SNDTIMEOUT 

```
static void dg_cli(FILE *fp, int sockfd, struct sockaddr *paddr, socklen_t paddr_len)
{
    int n;
    char buf[BUFF_SIZE];
    char recv[BUFF_SIZE + 1];

    struct timeval tv;
    tv.tv_sec = 5;
    tv.tv_usec = 0;
    setsockopt(sockfd,SOL_SOCKET,SO_RCVTIMEO,&tv,sizeof(tv));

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
            if(errno == EWOULDBLOCK){
                fprintf(stderr,"socket timeout\n");
                continue;
            }
            perror("recvfrom()");
            exit(1);
        }
        else
        {
            recv[n] = '\0';
            fputs(recv, stdout);
        }
    }
}
```
![LeetCode](https://user-images.githubusercontent.com/7200719/176080614-37861d77-bd43-4264-827b-bec9c191e40e.png)


# 3. IO中一系列读写函数的比较  

在讨论之前我们先介绍一下以下这些函数支持的flag（flag是这些函数其中一个参数），flag的取值可以或在一起：   
- MSG_DONROUTE（让本次读写不要查路由表，它的套接字设置选项SO_DONTROUTE的一次性版本）  
- MSG_DONTWAIT（让本次读写不要阻塞，它是文件描述符O_NONBLOCK的一次性版本）  
- MSG_OOB（指示本次发的是带外数据）  
- MSG_PEEK（仅仅查看，不会导致数据从缓冲区中丢弃）  
- MSG_WAITALL（一直读取直到读满位置，如果系统支持这个选项，那么我们可以不需要readn了，也类似于golang中io.ReadFull接口，一定读满n个字符或者出错才会返回）   

## 3.1 recv函数 和 send

```
ssize_t recv(int sockfd, void *buf, size_t len, int flags);
ssize_t send(int sockfd, const void *buf, size_t len, int flags);
```
这个函数和read一样，只不过多了falgs（flags上文已经讨论过了）   

## 3.2 readv和writev

readv函数可以将数据读取到多个缓冲区中  

```
ssize_t readv(int fd, const struct iovec *iov, int iovcnt);
ssize_t writev(int fd, const struct iovec *iov, int iovcnt);


struct iovec {
    void  *iov_base;    /* Starting address */
    size_t iov_len;     /* Number of bytes to transfer */
};

```
tips： **writev的写入多个缓冲区是一个原子操作**  

## 3.3  recvmsg 和 sendmsg  

![io-read-write](https://user-images.githubusercontent.com/7200719/176088403-a063c2dd-4a4e-4c24-abfa-a86fc3a630f6.png)

以上这些API的差异细则   
![截图 2022-06-28 11-53-15](https://user-images.githubusercontent.com/7200719/176088472-cd8620af-2f42-4490-9d3e-f7e6c403c776.png)

我们可以看到 recvmsg 和 sendmsg的特点是它们可以接受 ancillary 数据，ancillary数据又被称为控制信息（control message）


# 4. Ancillary数据（控制信息）  

这些控制数据存储在recvmsg/sendmsg的msg_control类型变量的参数中，该参数提供了一块buffer让内核可以写一些数据返回给应用进程，写入数据的格式是  

```
struct cmsghdr{ 
  size_t  cmsg_len;
  int     cmsg_level;
  int     cmsg_type;
  unsigned char cmsg_data[];j
};
```
也就是说这块区域可以存在多个cmsghdr类型的变量，并且它们依次从前到后排列（由于它们之间可能会存在padding，因此最好的方法是使用系统提供的一些宏来读取这些信息），可以使用宏来读取这里面的内容    

![截图 2022-06-28 14-29-47](https://user-images.githubusercontent.com/7200719/176108802-a282835c-f168-4d42-8a1c-1fdbf5f833f0.png)

使用伪代码如下图所示：  

```
struct msghdr msg;
struct cmsghdr *cmsgptr;
/* fill in msg structure */
/* call recvmsg() */
for (cmsgptr = CMSG_FIRSTHDR(&msg); 
        cmsgptr != NULL; 
        cmsgptr = CMSG_NXTHDR(&msg, cmsgptr))
{
    if (cmsgptr->cmsg_level == ... && cmsgptr->cmsg_type == ...)
    {
        u_char *ptr;
    }
}
```
那么，有哪些信息是放在这个ancillary里面的呢？（有哪些控制信息是放在这里面的呢？实际上recvmsg这种API设计的根本目的在于之前其他类型的read和write没有提供一个机制让内核返回一些除了数据之外的信息），包含的内容如下：  

![截图 2022-06-28 14-39-43](https://user-images.githubusercontent.com/7200719/176110984-bed82114-3851-43b9-908c-1f756a81ead0.png)
























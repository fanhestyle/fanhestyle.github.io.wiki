# 1. 简介

echo是一个简单的网络回响程序，客户端读取命令行输入，发送到服务端，服务端将接收的内容原样返回给客户端，客户端接收到服务端的回复，打印在命令行上  

# 2. 使用C的实现  

## 2.1 

客户端的实现：  

```
#include "utils.h"
#include <arpa/inet.h>
#include <errno.h>
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/socket.h>
#include <sys/types.h>
#include <unistd.h>

#define SERV_PORT 8899
#define LISTENQ 1024
#define MAXLINE 1024

static void str_cli(FILE *fp, int sockfd)
{
    char sendline[MAXLINE], recvline[MAXLINE];
    while (fgets(sendline, MAXLINE, fp) != NULL)
    {
        writen(sockfd, sendline, strlen(sendline));

        if (readline(sockfd, recvline, MAXLINE) == 0)
        {
            fprintf(stderr, "str_cli: server terminated prematurely!\n");
            exit(1);
        }
        fputs(recvline, stdout);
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

## 2.2 服务端的实现   

```
#include "utils.h"
#include <arpa/inet.h>
#include <errno.h>
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/socket.h>
#include <sys/types.h>
#include <unistd.h>

#define SERV_PORT 8899
#define LISTENQ 1024
#define MAXLINE 1024

static void str_echo(int sockfd)
{
    ssize_t n;
    char buf[MAXLINE];

again:
    while ((n = read(sockfd, buf, MAXLINE)) > 0)
    {
        writen(sockfd, buf, n);
    }

    if (n < 0 && errno == EINTR)
        goto again;
    else if (n < 0)
    {
        perror("read()");
        exit(1);
    }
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

    while (1)
    {
        clilen = sizeof(cliaddr);

        connfd = accept(listenfd, (struct sockaddr *)&cliaddr, &clilen);
        if (connfd < 0)
        {
            perror("accept()");
            continue;
        }

        childpid = fork();
        if (childpid < 0)
        {
            perror("fork()");
            continue;
        }
        else if (childpid == 0)
        {
            close(listenfd);

            char cliaddr_str[INET_ADDRSTRLEN];
            inet_ntop(AF_INET, (void *)&cliaddr.sin_addr, cliaddr_str, INET_ADDRSTRLEN);
            fprintf(stdout, "received from %s:%d\n", cliaddr_str, htons(cliaddr.sin_port));

            str_echo(connfd);
            exit(0);
        }
        close(connfd);
    }
}

```

## 2.3 需要使用的辅助函数 readn writen和readline

```
#include "utils.h"
#include <errno.h>
#include <sys/socket.h>
#include <unistd.h>

#define MAXLINE 1024

ssize_t /* Read "n" bytes from a descriptor. */
readn(int fd, void *vptr, size_t n)
{
    size_t nleft;
    ssize_t nread;
    char *ptr;

    ptr = vptr;
    nleft = n;
    while (nleft > 0)
    {
        if ((nread = read(fd, ptr, nleft)) < 0)
        {
            if (errno == EINTR)
                nread = 0; /* and call read() again */
            else
                return (-1);
        }
        else if (nread == 0)
            break; /* EOF */

        nleft -= nread;
        ptr += nread;
    }
    return (n - nleft); /* return >= 0 */
}
/* end readn */

/* include readline */
static int read_cnt;
static char *read_ptr;
static char read_buf[MAXLINE];

static ssize_t my_read(int fd, char *ptr)
{

    if (read_cnt <= 0)
    {
    again:
        if ((read_cnt = read(fd, read_buf, sizeof(read_buf))) < 0)
        {
            if (errno == EINTR)
                goto again;
            return (-1);
        }
        else if (read_cnt == 0)
            return (0);
        read_ptr = read_buf;
    }

    read_cnt--;
    *ptr = *read_ptr++;
    return (1);
}

ssize_t readline(int fd, void *vptr, size_t maxlen)
{
    ssize_t n, rc;
    char c, *ptr;

    ptr = vptr;
    for (n = 1; n < maxlen; n++)
    {
        if ((rc = my_read(fd, &c)) == 1)
        {
            *ptr++ = c;
            if (c == '\n')
                break; /* newline is stored, like fgets() */
        }
        else if (rc == 0)
        {
            *ptr = 0;
            return (n - 1); /* EOF, n - 1 bytes were read */
        }
        else
            return (-1); /* error, errno set by read() */
    }

    *ptr = 0; /* null terminate like fgets() */
    return (n);
}

ssize_t readlinebuf(void **vptrptr)
{
    if (read_cnt)
        *vptrptr = read_ptr;
    return (read_cnt);
}
/* end readline */

ssize_t /* Write "n" bytes to a descriptor. */
writen(int fd, const void *vptr, size_t n)
{
    size_t nleft;
    ssize_t nwritten;
    const char *ptr;

    ptr = vptr;
    nleft = n;
    while (nleft > 0)
    {
        if ((nwritten = write(fd, ptr, nleft)) <= 0)
        {
            if (nwritten < 0 && errno == EINTR)
                nwritten = 0; /* and call write() again */
            else
                return (-1); /* error */
        }

        nleft -= nwritten;
        ptr += nwritten;
    }
    return (n);
}
/* end writen */

```


# 3. 使用golang实现

echo程序包括客户端和服务端，我们从客户端开始说起：   

## 3.1 客户端 

golang编码需要解决下面的问题：  

1. 从命令行上输入一行   

使用bufio包可以做到这一点，可以有两种方式：   

（1）bufio.Scanner 提供了一个可以依次读取数据的工具（但是bufio.Scanner的缓冲区有限，它做不到读取任意大的数据，最大的缓冲区默认值是64K，如果需要更大那么需要通过调用Scanner.Buffer设置更大的缓冲区)   
```
scanner := bufio.NewScanner(inFile)

//adjust the capacity to your need (max characters in line)
const maxCapacity = 512*1024  
buf := make([]byte, maxCapacity)
scanner.Buffer(buf, maxCapacity)
```
使用bufio.Scanner读取命令行代码如下：   
```
scanner := bufio.NewScanner(os.Stdin)
for scanner := Scan() {
   Println(scanner.Text())
}
```
备注：Scanner会把读到的换行符吃掉（返回的Text中不包含换行符），需要注意一下！！！  


（2）bufio.Reader 并使用Reader提供的函数读取缓冲区的函数，包括 ReadSlice，ReadBytes，ReadString都可以做到读取一行的效果，只不过Readslice读到的内容是指向bufio.Reader内部一个缓存区的切片，因此使用Readslice得到的结果当一下次继续读取时，会导致之前的内容发生变化。而ReadBytes和ReadString由于把读取到的内容存储到了新的缓冲区，因此不会出现那种异常的结果，推荐使用后两个函数   

在bufio.Reader中存在一个Readline的函数，但是此函数略微有点复杂，它会在读取到底一行过长的时候，暂时保存一部分，并且把isprefix设置为true，之后再继续读直到遇到结尾字符为止，并且此次的读取会把isprefix设置会false，推荐不要使用这个函数，确实有点乱   

备注：使用ReadBytes读取到一行中，包含结尾的'\n'，也就是它不会把'\n'吃掉，这一点和Scanner不同，需要引起注意！！！

2. 读到的内容写回给Socket    

直接使用conn的接口就可以写回去：conn.Write，这个Write起到的作用类似于C语言中的writen函数  

3. 从conn中读取返回的一行  

这个还是和从stdin读取一行同理，也是使用bufio里面的Reader或者Scanner去读取   

综合以上的内容，给出最终完成的echo客户端的golang实现代码：   

```
package main

import (
	"bufio"
	"fmt"
	"io"
	"net"
	"os"
)

const (
	SERV_PORT = "8899"
)

func main() {

	if len(os.Args) != 2 {
		fmt.Fprintln(os.Stderr, "Usage:", os.Args[0], " <IPaddress>")
		os.Exit(1)
	}

	conn, err := net.Dial("tcp", net.JoinHostPort(os.Args[1], SERV_PORT))
	if err != nil {
		fmt.Fprintln(os.Stderr, "error dial server")
		os.Exit(1)
	}

	for {
		reader := bufio.NewReader(os.Stdin)
		line, err := reader.ReadBytes('\n')
		if err != nil {
			if err == io.EOF {
				break
			} else {
				fmt.Fprintln(os.Stderr, "error reading stdin")
				os.Exit(1)
			}
		}
		_, err = conn.Write(line)
		if err != nil {
			fmt.Fprintln(os.Stderr, "write error")
			os.Exit(1)
		}

		reader.Reset(conn)
		linestring, err := reader.ReadString('\n')
		if err != nil {
			fmt.Fprintln(os.Stderr, "error reading net.conn")
			os.Exit(1)
		}
		fmt.Print(linestring)
	}
}

```


## 3.2 服务端  

服务端需要首先listen，之后等待客户端的到来，accept之后就可以处理客户端的请求了，由于是一个echo程序，实际上就是拷贝读到的内容到读出的内容，在io中有一个函数非常好用就是 io.Copy，因为net.Conn既是一个Writer也是一个Reader，因此只需要进行copy即可，完整的代码如下所示：

```
package main

import (
	"fmt"
	"io"
	"net"
	"os"
)

const (
	SERV_PORT = "8899"
)

func main() {

	listener, err := net.Listen("tcp", net.JoinHostPort(net.IPv4zero.String(), SERV_PORT))
	if err != nil {
		fmt.Fprintln(os.Stderr, "listen error")
		os.Exit(1)
	}
	defer listener.Close()

	for {

		conn, err := listener.Accept()
		if err != nil {
			fmt.Fprintln(os.Stderr, "listen error")
			continue
		}

		go process(conn)
	}
}

func process(conn net.Conn) {
	fmt.Printf("receive from %s\n", conn.RemoteAddr().String())
	_, err := io.Copy(conn, conn)
	if err != nil {
		fmt.Fprintln(os.Stderr, "copy error")
		os.Exit(1)
	}
}

```

# 4. 小结  

通过对比我们很容易看出来，对于套接字编程，使用golang可以大幅减少代码量  











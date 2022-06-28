# 1. 简介

之前介绍的所有内容都是使用的数字IP和数字端口的方式，实际上更常用的一种方式是使用DNS服务获取域名和服务名来代替数字，更方便人类的记忆   

DNS的解析记录一般称之为RR，包括种类有：  
- A              A记录，一个ipv4的地址记录  
- AAAA           quad-A记录，一个ipv6的地址记录  
- MX             邮件记录
- CNAME          别名记录
- ptr            反向从ip地址查询域名


### 正向解析（从域名获取IP地址）

接口函数 gethostbyname   （该接口函数被标记为deprecated，建议使用 getaddrinfo,getnameinfo,gai_strerror)

### 反向解析 （从ip地址获取域名）

使用函数 gethostbyaddr   (该接口函数被标记为deprecated，建议使用getaddrinfo， getnameinfo， gai_strerror)

### 正向解析端口（从端口名获取端口数字）

函数 getservbyname 

### 反向解析端口（从端口数字获取端口名称）

函数 getservbyport 

# 2. 小结 

本课只需要掌握4个函数即可：  

- 查询域名到ip的转换（支持ipv4&ipv6） `getaddrinfo`  
- 查询ip到域名的转换（支持ipv4&ipv6） `getnameinfo`  
- 查询端口名到数字  `getservbyname`  
- 查询端口数字到端口名 `getservbyport` 

其他的函数基本都是过时的，不要去深究浪费时间   


# 3. getaddrinfo  

这个函数支持IPv4和IPv6,它实现了 gethostbyname和getservbyname的作用

函数原型 

```
#include <sys/types.h>
#include <sys/socket.h>
#include <netdb.h>

int getaddrinfo(const char*node, const char* service,
 const struct addrinfo *hints, struct addrinfo **res);

void freeaddrinfo(struct addrinfo *res);

const char *gai_strerror(int errcode);

struct addrinfo{ 
 int ai_flags;       
 int ai_family;      // AF_INET AF_INET6 AF_UNSPEC(返回所有v4和v6)
 int ai_socktype;    // SOCK_STREAM 或者 SOCK_DGRAM
 int ai_protocol;
 socklen_t ai_addrlen;
 struct sockaddr *ai_addr;
 char *ai_canonname;
 struct addrinfo *ai_next;
};

```
1. 如果node取值是NULL,并且hints.ai_flags是AI_PASSIVE，那么会生成一个监听的套接字（sockaddr的地址都是INADDR_ANY或者IN6ADDR_ANY_INIT)  
2. 如果node是NULL,但是hints.ai_flags不是AI_PASSIVE，那么套接字就是读写loopback的套接字   













































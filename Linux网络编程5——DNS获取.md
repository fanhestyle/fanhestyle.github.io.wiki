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




































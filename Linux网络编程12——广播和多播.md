# 1. 简介

# 2. 广播 

广播一般使用在LAN中，局域网的路由器并不会转发广播包，广播的ip地址一般是子网号255，我们编写广播的程序和普通的单播程序的区别在于，需要设置套接字的广播选项 SO_BROADCAST打开   


# 3. 多播  

## 3.1 IPV4多播地址映射  

多播的地址映射：  


先思考一下单播的情况：

A主机要给B主机发送数据包，那么A最终会形成一个以太帧（这个以太帧里面会记录A的MAC地址和B的MAC地址）

那多播呢？

A主机要给一群设备发送数据包，那MAC地址如何写呢？我们不能使用arp协议，因为使用arp返回的mac地址用谁的呢？这个没办法，于是我们只能“杜撰”出一个接收设备都识别的MAC地址，这个MAC地址就是我们说的ip到MAC的映射

映射思路：

简单暴力：

首先多播的MAC地址开头必须是 

01-00-5e （3个字节，占用24位）

由于MAC地址总共是6个字节（48位），于是我们还剩24位，但是IANA只给我们 23位，也就是

01            ————-   00 —————-5e ——————-A —————-B—————-C

00000001     00000000      01011110     ^

                                      | 0 这是第高24位（不分配使用，是0）     

                                          22 21 20——————————0 （低23位）

把剩余的23位 使用 组播 ip地址的低 23 位填充它，这样就形成了一个完整的MAC地址

![multicast (1)](https://user-images.githubusercontent.com/7200719/176440464-fb30d999-fba7-440b-abf8-6814a8c6dc59.png)

IPv4特殊的组播地址：  


```
224.0.0.1 （网络上的所有主机）   
224.0.0.2 （网络上的所有路由器）

224.0.0.0~ 224.0.0.255 (224.0.0.0/24) 这些地址被称为本地链路地址，保留使用
```


## 3.2 IPv6多播地址映射  

IPv6组播ip地址的特点是： 高两位一定是 ff， 

IPv6组播地址映射成MAC地址的规律： 低32位直接从IPv6地址拷贝过去，高16位（2个字节）一定是 0x33 0x33   

ff01::1和ff02::1 是类似于IPv4中的 224.0.0.1的多播地址，表示链路中所有的设备  

ff01::2和ff02::2以及ff05::2是所有链路中的路由器    



# 4. 多播编程  

多播涉及到的API不多，包括9个套接字选项而已，其中3个和发送有关，6个和接收有关    

## 4.1 发送相关的3个多播套接字选项     

### 4.1.1  IPv4    

IP_MULTICAST_IF      --> 指定多播外出接口

IP_MULTICAST_TTL     --> 指定多播外出TTL

IP_MULTICAST_LOOP    ---> 本地lo接口是否接收多播


### 4.1.2 IPv6   

IPV6_MULTICAST_IF   

IPV6_MULTICAST_HOPS   

IPV6_MULTICAST_LOOP   


## 4.2  多播加入组（接收端）的6个套接字参数   

### 4.2.1  IPv4  

套接字名称                         套接字类型                   描述  

IP_ADDR_MEMBERSHIP        struct ip_mreq                 加入一个多播组  
IP_DROP_MEMBERSHIP        struct ip_mreq                 离开多播组  
IP_BLOCK_SOURCE           struct ip_mreq_source          阻止一个多播组中的来源（不接受某个来源的多播数据包）
IP_UNBLOCK_SOURCE         struct ip_mreq_source          放开之前的阻止  
IP_ADD_SOURCE_MEMBERSHIP    struct ip_mreq_source        加入SSM组（WAN上的多播，目前几乎不可用）  
IP_DROP_SOURCE_MEMBERSHIP   struct ip_mreq_source        离开SSM组（WAN上的多播，目前几乎不用）


### 4.2.2 IPv6

名字几乎一样，把IP前缀修改成 MCAST（比如IP_ADD_MEMBERSHIP修改为MCAST_JOIN_GROUP）   


## 4.3 编写代码  

编码十分的简单，我们只需要为套接字文件描述符设置socketopt即可加入和离开组播     

注意socket的地址分类在 IPPROTO_IP 下面   











 

















 




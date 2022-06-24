# 1. 简介

本文探讨echo程序在客户端和服务端交互过程中会发生的情况，包括正常和异常的情形 【首先明确以上讨论都是针对C语言编写的版本】，由于golang编写的版本使用的是golang的协程，因此并不能看得到子进程的一些状态   
 
# 2. 正常终止  

（1）服务端启动：可以使用 ss -4 -ta 查询当前的状态是监听在 0.0.0.0上   
（2）客户端启动：会导致服务端fork一个子进程，ss -4 -at 可以查看到有两个ESTABLISED进程（本机测试）和一个监听进程   
（3）客户端发送数据，服务端响应，正常流程   
（4）客户端键入Ctrl+D（终止符会导致fgets返回NULL,从而结束进程）   
（5）服务端收到客户端的FIN之后结束进程，通过 ss -4 -at 可以查看到出现一个LISTEN和一个TIME_WAIT的进程  

## 2.1 正常终止额外的小问题  

我们发现之前在第1课中写的程序，当结束客户端之后，服务端中fork的子进程结束，给父进程发送SIGCHLD,但是父进程没有响应函数，导致出现僵尸进程   

解决方式： 添加进程处理函数   

```
signal(SIGCHLD, sig_chld_handler);
实现sig_chld_handler函数
```
```
void sig_chld_handler(int signo)
{
    pid_t pid;
    int stat;

    pid = wait(&stat);
    printf("child %d terminated\n", pid); //信号处理函数中不应该包含不可重入的函数，此处仅仅演示用
    return;
}
```
这样做并不能完全解决这个问题，原因在于如果非常多的客户端几乎同时挂断连接，那么导致非常多的信号几乎同时到达，由于标准信号SIGCHLD是不排队的，会导致有一部分信号无法响应，而出现部分的僵尸线程 （问题依然没完全解决）    

## 2.2 继续改进（waitpid）

之所以出现上述问题是由于 wait的阻塞造成的（如果有子进程还在运行，那么wait就会被阻塞，当有子进程在运行时没有任何办法能阻止wait被阻塞），于是我们应该使用非阻塞的waitpid，程序修改为：

```
static void sig_chld_handler(int signo)
{
    pid_t pid;
    int stat;

    while ((pid = waitpid(-1, &stat, WNOHANG)) > 0)
        printf("child %d terminated\n", pid);

    return;
}

```
这样修改之后，经过测试一切正常，可以完全结束掉所有的子进程而不会出现僵尸进程    


![截图 2022-06-24 23-10-28](https://user-images.githubusercontent.com/7200719/175564517-80cda6ae-2d36-459a-8cf9-c2b28cbb6c0c.png)


# 3. 异常终止情况1












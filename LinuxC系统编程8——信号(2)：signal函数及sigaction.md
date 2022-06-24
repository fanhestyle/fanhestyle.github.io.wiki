# 1. 概述 

本文主要论述在Linux中的signal以及sigaction函数  

signal函数的原型如下：  

```
       #include <signal.h>

       typedef void (*sighandler_t)(int);

       sighandler_t signal(int signum, sighandler_t handler);
```
signal是ISO中标准化的函数，但是遗憾的是标准化的语义在各个不同的类Unix系统中是不可移植的，因此原则上完全不推荐使用signal函数，而是推荐使用可移植的 sigaction 函数，本文我们研究一下 signal 在Linux下的语义，使用sigaction编写一个在Linux下的signal函数的等价版本   


# 2. 小试牛刀使用singal

```
#include <signal.h>
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

static void int_handler(int s) { write(1, "!", 1); }

int main() {
  int i;

  signal(SIGINT, int_handler);

  for (i = 0; i < 10; i++) {
    write(STDOUT_FILENO, "*", 1);
    sleep(1);
  }

  exit(0);
}
```
这个程序实现的效果是每秒钟输出一个*,我们可以在输出过程中按下 Ctrl+C 发送SIGINT信号，这时候SIGINT会输出一个!  

## 2.1 探讨下面的现象  

当运行程序之后，我们立刻按住Ctrl+C 不放，我们会发现程序会迅速打印一串! 之后退出，明显发现程序并没有执行10秒钟，这是什么原因呢？   

原因如下： **信号会中断阻塞的系统调用！**, 当我们在调用read等函数时会被信号打断，sleep函数也会被信号打断，从而导致计时失效  

## 2.2 改进一些代码中阻塞应用对于信号的处理   

比如以下程序代码：  
```
sfd = open(argv[1], O_RDONLY);
if(sfd < 0)
{
  perror("open()");
  exit(1);
}

```
可以修改为：   

```
do 
{
  sfd = open(argv[1], O_RDONLY);
  if(sfd < 0)
  {
     if(errno != EINTR)
     {
        perror("open()");
        exit(1);
     }
}while(sfd < 0);

```

# 3. sigaction的使用   

sigaction相比较signal有以下的几大优势：   

（1） sigaction可以在信号响应的时候block住更多的信号     
     我们直到信号处理函数在处理函数调用过程中会block住它自身的信号名（假设SIGINT的handler函数，它会在运行过程中由内核自动block SIGINT信号），sigaction可以让我们有更大的设置灵活度，可以在响应信号的时候block更多的信号，防止在信号函数处理过程中嵌套的调用信号处理函数，有时候会造成一些函数重入的问题   

（2） sigaction可以让我们控制响应信号的来源  
    我们有时候需要知道信号的来源地是什么，比如我们的一个信号响应函数，在其他用户恶意发送信号（比如使用终端上的命令 kill 往我们进程发送信号时），我们要可以屏蔽这些来自其他进程的信号，只响应系统信号   

（3） sigaction可以设置更多的flag，包括信号是否在执行一次之后恢复default等   

（4） signal无法在不改变信号处理函数的时候获取当前信号处理函数，但是sigaction却可以  



```
#include <signal.h>

int sigaction(int signum, const struct sigaction *act,
                     struct sigaction *oldact);
```

参数如下：  
（1） signum：响应的信号编号    
（2） sigaction：对信号设置的结构体   

```
           struct sigaction {
               void     (*sa_handler)(int);
               void     (*sa_sigaction)(int, siginfo_t *, void *);
               sigset_t   sa_mask;
               int        sa_flags;
               void     (*sa_restorer)(void);
           };
```
结构体描述如下：   
- sa_handler ：这个就是信号处理函数，是和signal函数一样的    
- sa_sigaction: 这个也是信号处理函数，它的第2个参数可以控制信号的来源信息（比如判断信号是否来自于内核或者用户进程等),第三个参数是指是setcontext中的一个ucontext的参数，一般我们并不用（它是一个上下文切换的结构体）     
（备注：第一个sa_handler和第二个参数sa_sigaction 仅能使用一个，不能都设置（在某些平台上可能是一个Union））    
- sa_mask：信号的屏蔽字 （也就是在信号处理函数过程中可以屏蔽更多的其他信号）   
- sa_falgs: 信号的更多控制变量，当我们使用三参数的sa_sigaction时，必须要包含一个枚举变量 SA_SIGINFO  
- （sa_restorer)  不是给应用程序使用的，POSIX规范中不包含这个字段，我们不用关心    

# 4. Linux中的signal的实现  

在阅读APUE一书中关于信号的章节时，我们了解到 signal的语义的多样性，是由于这个函数太古老了，许多系统实现了不同的语义导致难以标准化，因此在正式的软件中应该不要使用这个函数，signal中关键的语义包括有：  

- 信号处理函数在处理完成之后是否继续保持而不恢复到系统的默认处理  
- 信号在处理过程中是否屏蔽自身信号（比如SIGINT的handler在运行过程中是否block住SIGINT）  
- 是否重启被打断的slow systemcall   

逐一解释一下：  （1）在上古时代每一个信号处理函数的设置只有一次效果，之后还需要手动再设置，类似于一次闹钟而不是周期性的闹钟  （2）信号是否屏蔽自身防止重入  （3）在信号处理函数中调用 `read` 等slow系统调用的时候是否自动帮我们处理EINTR错误    

Linux下的signal函数语义如下：（1）会设置周期性闹钟  （2）会屏蔽自身信号  （3）不会帮忙处理EINTR   


使用sigaction实现signal的代码如下图:  

```
typedef void (*sighandler_t)(int);

sighandler_t signal(int sig, sighandler_t handler)
{
    struct sigaction newDisp, preDisp;

    newDisp.sa_handler = handler;
    sigemptyset(&newDisp.sa_mask);
    newDisp.sa_flags = SA_RESTART; //会重启某些被信号中断的系统调用，详细列表参考 man 7 signal

    if(sigaction(sig,&newDisp,&preDisp) == -1)
        return SIG_ERR;
    else
        return preDisp.sa_handler;
}
```

以上探讨的是Linux下的语义，其他类Unix系统参考对应的手册   


   


































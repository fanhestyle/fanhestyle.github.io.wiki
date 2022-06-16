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

# 3. 
































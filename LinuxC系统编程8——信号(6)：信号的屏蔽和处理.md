# 1. 简介 

本节主要探讨信号屏蔽字，我们直到在进程中维护着两个信号的结构体，一个是信号屏蔽字（mask）， 一个是未决信号字（pending），在信号的响应原理中我们已经讨论了这2者的作用，本文主要介绍如何操作这两者    

# 2. 信号屏蔽  

信号屏蔽可以使用如下的函数进行操作   

（1）首先我们需要申请一个sigset_t的信号集，对其进行赋值  
  

```
#include <signal.h>

int sigemptyset(sigset_t *set);  //清空set中所有的信号位
int sigfillset(sigset_t *set);   //设置set中所有的信号位
int sigaddset(sigset_t *set, int signum); //设置set中某个信号位
int sigdelset(sigset_t *set, int signum);  //移除set中某个信号位
int sigismember(const sigset_t *set, int signum); //判断set中某个信号位是否被设置

```

（2） 接下来我们需要把这个sigset_t设置到信号屏蔽字 mask 中   

```
#include <signal.h>

int sigprocmask(int how, const sigset_t *set, sigset_t *oldset);
```

结合上面两个函数，最基本的用法如下图：   

```
static void int_handler(int s) { write(1, "!", 1); }

int main() {
  int i;
  sigset_t set;
  sigemptyset(&set);
  sigaddset(&set, SIGINT);

  signal(SIGINT, int_handler);

  for (int j = 0; j < 1000; j++) {
    sigprocmask(SIG_BLOCK, &set, NULL);
    for (i = 0; i < 5; i++) {
      write(STDOUT_FILENO, "*", 1);
      sleep(1);
    }
    write(1, "\n", 1);
    sigprocmask(SIG_UNBLOCK, &set, NULL);
  }

  exit(0);
}
```

我们还可以保留就有的信号集，通过sigprocmask中的old进行恢复之前设置的信号集    

```
  sigset_t set, oset;
  sigemptyset(&set);
  sigaddset(&set, SIGINT);

  signal(SIGINT, int_handler);

  for (int j = 0; j < 1000; j++) {
    sigprocmask(SIG_BLOCK, &set, &oset);
    for (i = 0; i < 5; i++) {
      write(STDOUT_FILENO, "*", 1);
      sleep(1);
    }
    write(1, "\n", 1);
    sigprocmask(SIG_SETMASK, &oset, NULL);
  }
```

# 3. 未决信号  

在Linux系统调用中提供了一个获取pending位的信号，函数是   

```
#include <signal.h>
int sigpending(sigset_t *set);
```
由于并没有设置pending信号位的函数，这个函数只是一个”只读“的函数，因此设置进程中pending的函数在实际开发中意义不大  

# 4. setjmp和longjmp的缺陷 

我们在调用setjmp和longjmp的时候不能从信号处理函数往外跳，原因在于：  
1. 我们进入信号处理函数之前，内核帮我们把pending和mask中响应的信号位设置为0   
2. 如果我们从信号处理函数往外跳的时候，这样会导致信号处理函数没法执行它结束之后回到内核态把mask和pending
还原的操作   
3. 如果longjmp之后会导致某个信号位的mask是0，进程无法再接收该类型的信号  

标准提供了我们新的函数 sigsetjmp 和 siglongjmp，这两个函数可以保存信号字，这样在跳转的时候可以恢复信号屏蔽字和pending信号位

# 5. sigsuspend函数 

sigsuspend函数的效果和pause类似，等待一个信号打断我们的等待。 pause会被任意一个信号所打断，但是sigsuspend函数可以设置它想要屏蔽的信号（也就是被它设置之外的其他信号打断，它设置的这些信号没法打断它），类似这样的机制：

```
#include <signal.h>
int sigsuspend(const sigset_t *mask);
``` 
类似于 sigsuspend上面挂着一个牌子：上面写着：以上我牌子上的信号我接收到之后会被sleep（我不处理），其他类型的信号我会处理，并且会导致程序跳过我继续往后执行，它等价于下面三行操作的原子化操作：  

sigsuspend(&myset);

```
sigset_t tmpset;
sigprocmask(SIG_SETMASK, &myset, &tmpset);
pause();
sigprocmask(SIG_SETMASK, &tmpset, NULL);
```

# 6. 示例说明  

我们想实现这样一个效果：

我们可以使用信号来驱动程序的运行，比如我们按下Ctrl+C让程序跑一个循环（打印5个*)，但是在程序打印5个*的过程中，我们不希望程序被Ctrl+C信号打断。  

## 6.1 使用pause实现的效果  

```
static void int_handler(int s) { write(1, "!", 1); }

int main() {
  int i;
  sigset_t set, oset;

  signal(SIGINT, int_handler);

  sigemptyset(&set);
  sigaddset(&set, SIGINT);

  while(1) {
    sigprocmask(SIG_BLOCK, &set, &oset);
    for (i = 0; i < 5; i++) {
      write(STDOUT_FILENO, "*", 1);
      sleep(1);
    }
    write(1, "\n", 1);
    sigprocmask(SIG_SETMASK, &oset, NULL);
    pause();
  }

  exit(0);
}
```
以上程序可以实现部分想要的效果，我们执行程序，观察输出：

```
*****   (第一次我们不干预）
^c!***** (此时我们按下Ctrl+C，驱动程序跑了一圈，期间我们也不干预）
^c!**^C*** (此时我们按下Ctrl+c，驱动程序跑一圈，中途我们干预，按下一次Ctrl+C）
!        
           最后一次的操作导致程序打印5个*之后，接着打印一个!，然后暂停住了  
```
分析：最后一次发生了什么？   

我们发现最后一次出现的情况是：当我们在输出循环的过程中按下ctrl+c的时候，程序产生了SIGINT信号，于是在

```
sigprocmask(SIG_SETMASK, &oset, NULL);
  //实际上打印的最后那个! 是由于信号在这里被处理了，还没来得及进入pause
pause();
```

这两行之间出现了信号被响应，从而导致先出现了信号被响应，接着才进入到pause，究其根本原因在于这里的procmask和pause之间不是原子的操作   


## 6.2 使用sigsuspend函数  









































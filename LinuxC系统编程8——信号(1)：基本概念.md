# 1. 概述 

信号的处理对应生活中的某种场景，我们需要处理未知的一些事件，这些事件什么时候发生，以及是否会发生都无法预先得知。这类事件一般是我们称之为”异步“的事件。  

对于异步事件的处理有两种方式：（1）轮询的方式【查询法】 （2）通知的方式【通知法】  

```
比如这样一个场景，我们要去抓鱼，可以有两种方式：（1）用一个渔网一直去网鱼 （2）用鱼竿去钓鱼，我们只需要根据浮标的提示是否有鱼到来，那么什么时候用（1）什么时候用（2）呢？ 很显然当鱼比较多的时候，比如鱼塘收网的时候，我们用（1）查询的方法可以很容易捕获到鱼，但是对于事件比较稀疏发生的情况，我们适合于使用（2）的方式等待事件到来的通知 
```

对于异步事件处理的手段有4类：  
（1）信号+进程的方式  
（2）多线程    
（3）IO多路复用    
（4）轮询的方式，异步IO

# 2. Linux中所有的信号  

可以使用 `kill -l` 查看Linux中所有的信号枚举变量，常见的部分信号如下图：  

```
 1) SIGHUP	 2) SIGINT	 3) SIGQUIT	 4) SIGILL	 5) SIGTRAP
 6) SIGABRT	 7) SIGBUS	 8) SIGFPE	 9) SIGKILL	10) SIGUSR1
11) SIGSEGV	12) SIGUSR2	13) SIGPIPE	14) SIGALRM	15) SIGTERM
16) SIGSTKFLT	17) SIGCHLD	18) SIGCONT	19) SIGSTOP	20) SIGTSTP
21) SIGTTIN	22) SIGTTOU	23) SIGURG	24) SIGXCPU	25) SIGXFSZ
26) SIGVTALRM	27) SIGPROF	28) SIGWINCH	29) SIGIO	30) SIGPWR
31) SIGSYS	34) SIGRTMIN	35) SIGRTMIN+1	36) SIGRTMIN+2	37) SIGRTMIN+3
38) SIGRTMIN+4	39) SIGRTMIN+5	40) SIGRTMIN+6	41) SIGRTMIN+7	42) SIGRTMIN+8
43) SIGRTMIN+9	44) SIGRTMIN+10	45) SIGRTMIN+11	46) SIGRTMIN+12	47) SIGRTMIN+13
48) SIGRTMIN+14	49) SIGRTMIN+15	50) SIGRTMAX-14	51) SIGRTMAX-13	52) SIGRTMAX-12
53) SIGRTMAX-11	54) SIGRTMAX-10	55) SIGRTMAX-9	56) SIGRTMAX-8	57) SIGRTMAX-7
58) SIGRTMAX-6	59) SIGRTMAX-5	60) SIGRTMAX-4	61) SIGRTMAX-3	62) SIGRTMAX-2
63) SIGRTMAX-1	64) SIGRTMAX
```     
从1到31的信号是标准信号，从34开始（信号名称中包含有RT(real-time))的信号是实时信号    

关于信号的处理默认的方式大部分的标准信号都是直接终止程序，或者是终止程序+Core文件，Core文件的产生需要我们允许它产生，默认情况下用户的ulimit限制了Core文件的产生，可以观察   

```
$ ulimit -a 
查看到core的size限制最大是0（也就是默认不让产生core文件）
我们可以修改一下
$ ulimit -c 10240 （让core文件的最大size为10M）
```
经过修改之后，如果程序的默认处理是终止+core的话，会产生一个名字是 `core.进程号` 的文件   

# 3. 键盘触发的信号 

以下是由于键盘操作引发的信号：

```
tips: 事实上这些设置都是line discipline上设置的，我们可以使用stty进行修改
```

- Ctrl+C  --> SIGINT   
- Ctrl+\  --> SIGQUIT  
- Ctrl+Z  --> SIGTSTP  

# 4. 无法被设置的信号  

有两个特殊的信号无法捕获和设置handler，这两个信号是：  

- SIGKILL    

- SIGSTOP   

# 5. 其他易混淆的信号   

- SIGTERM   
  这个信号是我们使用 kill命令，不给任何参数的时候，默认会发送的信号   

我们在使用 kill 命令的时候，有时候会使用 kill -9 这样的命令，它实际上发送给进程的是 SIGKILL信号（由于SIGKILL信号无法被应用进程所捕获，因此它提供了一种强行结束进程的方式）  

```
tips:  kill -9 和 kill -SIGKILL 和 kill -KILL 是一样的
```

# 6. 某些意外的击键导致的情况（非信号）

有时候使用vim或者其他软件时，当不小心按下 Ctrl+S 的时候，发现整个屏幕停止了，这个由于终端的一些设置导致的问题，这个被称为 Software Flow Control(XON/XOFF flow Control)，是老式的终端配置，终端的驱动会在用户按下 Ctrl+S的时候关闭TTY的缓冲区接收机制，从而导致无法在接收新的键盘输入，我们需要按下 Ctrl+Q 恢复 （参考： https://unix.stackexchange.com/questions/72086/ctrl-s-hangs-the-terminal-emulator），注意：这两个组合键并不会产生信号，注意一下  









 



























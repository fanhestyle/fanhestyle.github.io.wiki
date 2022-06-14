# 1. 概述

本文主要介绍Linux中进程相关的内容，进程相关的内容包括

- 1. 进程的创建    
- 2. 进程的消亡     
- 3. 进程的资源回收  

# 2. 进程的产生

使用fork函数，fork函数产生的效果：克隆一份父进程，克隆之后除了以下内容不一样外，其他都一样  

- pid和ppid不一样   
- 返回值不一样  
- 未决信号不继承  
- 文件锁不继承  
- 资源利用率清零  

**fork之后的父子进程的运行顺序是不可预知的**   

小测验：观察以下程序，给出为什么重定向到文件会打印两次 "Begin"?  

```
int main() {
  printf("Begin\n", (long)getpid());
  pid_t pid = fork();

  if (pid < 0) {
    perror("fork");
    exit(1);
  }

  if (pid == 0) {
    printf("[%ld]: Child is working\n", (long)getpid());
  } else {
    printf("[%ld]: Parent is working\n", (long)getpid());
  }

  printf("End\n", (long)getpid());
}
```

答：在命令行上运行结果是正常的，打印一次Begin，但是一旦重定向到文件中，由于缓冲区模式变成了全缓冲，导致无法父进程的缓冲区还没有来得及刷新便被fork了，于是子进程中也包含有一个未刷新的缓冲区内容，于是Begin会打印2次。如果只想输出一次Begin，那么可以在fork之前调用一次 fflush(NULL); 

# 3. 多进程示例程序  

如下图所示是一个判断质数的问题   

```
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

#define LEFT 30000000
#define RIGHT 30000200

int main() {
  int i, j;

  for (i = LEFT; i <= RIGHT; i++) {
    int pid = fork();
    if (pid < 0)
      continue;
    else if (pid > 0) {

    } else {
      int mark = 1;
      for (j = 2; j < i / 2; j++) {
        if (i % j == 0) {
          mark = 0;
          break;
        }
      }
      if (mark)
        printf("%d is a primer!\n", i);

      exit(0);
    }
  }

  exit(0);
}
```
这个程序相比较单进程的程序，可以大幅减少计算的时间，比较如下：  

```
hzx@hzx-vm:~/workspace/linuxc/process$ time ./primer1 > /dev/null

real    0m0.714s
user    0m0.715s
sys     0m0.000s
hzx@hzx-vm:~/workspace/linuxc/process$ time ./primer2 > /dev/null 

real    0m0.061s
user    0m0.000s
sys     0m0.013s
hzx@hzx-vm:~/workspace/linuxc/process$ 
```

tips:   
```
结束一个进程可以使用两个命令： kill 或者 killall，kill使用进程的ID号，而killall使用进程名
```

# 4. fork的写时拷贝  

fork在目前使用了写时拷贝的技术，这样当父子进程共享一些资源的时候，如果某一个进程尝试写一些资源，这时候谁去改写谁就拷贝那份资源，然后自己再修改自己拷贝的那一份数据   

# 5. 进程的资源回收  

进程的资源回收主要是使用 wait 函数，wait函数如下：  

```
       #include <sys/types.h>
       #include <sys/wait.h>

       pid_t wait(int *wstatus);
       pid_t waitpid(pid_t pid, int *wstatus, int options);
       int waitid(idtype_t idtype, id_t id, siginfo_t *infop, int options);
```

## 5.1 进程终止的方式  

由于使用wait函数的时候会涉及到一些宏，需要了解进程的退出情况才能理解这些宏，目前进程退出的方式有：

1. 5种正常终止  
   - 从main函数返回  
   - 调用exit  
   - 调用_exit或者_Exit  
   - 最后一个线程从其启动的例程中返回  
   - 最后一个线程调用了pthread_exit
2. 3种异常终止   
   - 调用abort函数(作用是给当前进程发送一个SIGABRT信号杀死当前进程）  
   - 接收到一个信号并终止   
   - 最后一个线程对其取消请求作出响应  





















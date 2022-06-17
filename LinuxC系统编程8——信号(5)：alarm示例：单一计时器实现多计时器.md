# 1. 简介

本文使用一个单一的计时器（如一个alarm）实现多个计时器的效果    

我们直到如果调用alarm多次的时候，最终其效果的是最后一次的那个alarm，如何实现我们只使用一个计时器，可以实现多个计时的效果呢？就是本文要实现的内容   

实现原理：  

1. 使用一个alram为1s的定时器，计时，将多个计时任务作为job添加到jobs列表中  
2. 当alram定时结束之后，我们对于信号进行处理，遍历jobs列表中的job，对job的时长-1   
3. 当job的时长为0时，调用响应的job的handler函数   
4. 对job的管理可以使用类似于之前令牌桶中的思路封装模块   

初步的头文件如下图所示：  

```
#pragma once

#define JOB_MAX 1024

// any-time_job_function_type
typedef void at_jobfunc_t(void *);

/*
return value:
     >= 0:正常，返回ID号
     < 0:
        -EINVAL：失败参数非法
        -ENOSPC：失败，time数组已满
        -ENOMEM：失败，申请内存失败
*/
int at_addjob(int sec, at_jobfunc_t *jobp, void *arg) {}

/*
return value:
      == 0: 成功，任务取消成功
      == -EINVL：失败，参数非法
      == -EBUSY  失败，指定任务已完成
      == -ECANCELED 失败，指定任务重复取消
*/

int at_canceljob(int id) {}

/*
return value:
    == 0： 成功，指定任务成功释放
    == -EINVL: 失败，参数非法
*/
int at_waitjob(int id) {}


/*
暂停某个任务
*/
int at_stopjob(int id) {}

/*
继续被暂停的任务
*/
int at_resumejob(int id) {}

```   

使用这个job的主程序如下图所示：   

```
#include <errno.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>

#include "anytime.h"

static void f1(void *s) { fprintf(stdout, "%s\n", (char *)s); }
static void f2(void *s) { fprintf(stdout, "%s\n", (char *)s); }
static void f3(void *s) { fprintf(stdout, "%s\n", (char *)s); }

int main() {
  puts("Begin!");

  int job1 = at_addjob(5, f1, "aaa");
  if (job1 < 0) {
    fprintf(stderr, "at_addjob():%s\n", strerror(-job1));
    exit(1);
  }

  int job2 = at_addjob(2, f2, "bbb");
  if (job2 < 0) {
    fprintf(stderr, "at_addjob():%s\n", strerror(-job2));
    exit(1);
  }

  int job3 = at_addjob(7, f3, "ccc");
  if (job1 < 0) {
    fprintf(stderr, "at_addjob():%s\n", strerror(-job3));
    exit(1);
  }

  puts("End!");

  exit(0);
}
```

tips: 可以使用setitimer的方式来设置时钟，它比alarm函数更好：  

1. 提供了更好的时钟定时精度   
2. 提供了不累计的时钟精度   
3. 闹钟到期后会自动重启下一次计时  









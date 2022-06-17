# 1. 简介 

我们之前在未引入信号之前的程序都是同步阻塞的程序，在引入信号之后我们可以有一些异步处理的手段，本文通过介绍alarm信号处理的简单示例，演示一下利用信号如何编写实际的程序   

# 2. 编写一个按时间进程cat的程序  

使用信号控制一个变量的改变，在变量被改变之后执行一些代码，然后把变量置回原值，等待下一次信号的改变   

```
#include <errno.h>
#include <fcntl.h>
#include <signal.h>
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

static int loop = 0;

static void alarm_handler(int s) {
  alarm(1);
  loop = 1;
}

// character per second
#define CPS 10
#define BUFSIZE CPS
#define ALRM_INTERVAL 1

int main(int argc, char **argv) {
  int sfd, dfd = STDOUT_FILENO;
  char buf[BUFSIZE];
  int len, ret, pos;

  if (argc < 2) {
    fprintf(stderr, "Usage: %s <filename> \n", argv[0]);
    exit(1);
  }

  signal(SIGALRM, alarm_handler);
  alarm(ALRM_INTERVAL);

  do {
    sfd = open(argv[1], O_RDONLY);
    if (sfd < 0) {
      if (errno != EINTR) {
        perror("open()");
        exit(1);
      }
    }
  } while (sfd < 0);

  while (1) {

    while (!loop)
      pause();
    loop = 0;

    while ((len = read(sfd, buf, BUFSIZE)) < 0) {
      if (errno == EINTR)
        continue;
      perror("read()");
      break;
    }

    if (len == 0)
      break;

    pos = 0;
    while (len > 0) {
      ret = write(dfd, buf + pos, len);
      if (ret < 0) {
        if (errno == EINTR)
          continue;
        perror("write()");
        exit(1);
      }
      pos += ret;
      len -= ret;
    }
  }

  close(sfd);

  exit(0);
}
```
以上代码实现的是一个漏桶的流控算法，如果我们是去读一个设备，如果这个设备过来的数据非常多，那么我们也是不紧不慢的1秒钟10个字符的输出，如果设备过来的数据非常稀疏，那么我们会在while循环中判断 errno == EINTR 的循环处卡主，在while循环中死等着。这样其实不太符合我们实际应用的情况，我们希望达到这样一种效果：如果数据来的比较多，我们就输出比较快，如果数据来的比较少我们就输出比较慢，这样更符合实际应用的场景    


# 3. 改进的令牌桶流控算法   

令牌桶可以达到这样一个效果：  
1. 我们程序正常情况下以1s 10个字节的速率传输   
2. 当我们发现没有数据可读时，我们攒一些令牌，让我们可以多读一些数据，比如3s没有数据，那么我们的令牌可以攒到30个，也就是说下次来一波数据的时候，我们可以一次性读30个字节（把之前攒的令牌消耗掉）  
3. 这样的效果让用户的感觉是相对于漏桶比较灵活一些   

```
tips: 实现的算法过程中我们使用了 token来替代loop，因为loop是bool类型的值，因此只有true和false，但是我们token可以计数了，这样可以控制我们的while循环运行多少次，仔细体会代码. 这种感觉有点像多线程中的mutex和semaphore,一个是独占，一个允许多个使用（类似于int和bool控制变量的区别）
```

```
#include <errno.h>
#include <fcntl.h>
#include <signal.h>
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

// character per second
#define CPS 10
#define BUFSIZE CPS
#define BRUST 100 //令牌的上限
#define ALRM_INTERVAL 1

//static int token = 0;
//下面这行可以确保对于token的取值和赋值操作都是原子操作
static sig_atomic_t token = 0;

static void alarm_handler(int s) {
  alarm(1);
  token++;
  if (token > BRUST)
    token = BRUST;
}

int main(int argc, char **argv) {
  int sfd, dfd = STDOUT_FILENO;
  char buf[BUFSIZE];
  int len, ret, pos;

  if (argc < 2) {
    fprintf(stderr, "Usage: %s <filename> \n", argv[0]);
    exit(1);
  }

  signal(SIGALRM, alarm_handler);
  alarm(ALRM_INTERVAL);

  do {
    sfd = open(argv[1], O_RDONLY);
    if (sfd < 0) {
      if (errno != EINTR) {
        perror("open()");
        exit(1);
      }
    }
  } while (sfd < 0);

  while (1) {

    while (token <= 0)
      pause();
    token--; //此处可能由于不是原子操作，导致竞争条件，如果修改token类型，可以解决

    while ((len = read(sfd, buf, BUFSIZE)) < 0) {
      if (errno == EINTR)
        continue;
      perror("read()");
      break;
    }

    if (len == 0)
      break;

    pos = 0;
    while (len > 0) {
      ret = write(dfd, buf + pos, len);
      if (ret < 0) {
        if (errno == EINTR)
          continue;
        perror("write()");
        exit(1);
      }
      pos += ret;
      len -= ret;
    }
  }

  close(sfd);

  exit(0);
}
```

# 4. 封装一个简单的令牌桶库  

头文件  

```
#pragma once

//令牌桶的上限（允许申请多少个令牌桶）
#define MYTBF_MAX  1024
//可以通过void方式来隐藏内部实现
typedef void mytbf_t;

mytbf_t* mytbf_init(int, int);
int mytbf_fetchtoken(mytbf_t *, int);
int mytbf_returntoken(mytbf_t*, int);
int mytbf_destroy(mytbf_t *);
```

实现文件  

```
#include "mytbf.h"
#include <errno.h>
#include <signal.h>
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>

/*
模块化编程思想：假设我们编写的模块是在一个大的项目中作为一部分来使用
我们编写的代码必须要确保进入我们模块和出去我们模块的全局外部状态是
一致的
*/

struct mytbf_st {
  int cps;   //每秒钟的流控（char per second)
  int burst; //最大令牌值
  int token; //令牌数
  int pos;   //令牌桶在数组中的位置
};

static int inited = 0;

typedef void (*sighandler_t)(int);
static sighandler_t alarm_handler_save;

//令牌桶的数组
//库支持1024个不同类型的token，并把它们放在数组中统一管理
static struct mytbf_st *job[MYTBF_MAX];

static int get_free_pos(void) {
  for (int i = 0; i < MYTBF_MAX; i++) {
    if (job[i] == NULL)
      return i;
  }
  return -1;
}

static void alarm_handler(int s) {
  alarm(1);

  for (int i = 0; i < MYTBF_MAX; i++) {
    if (job[i] != NULL) {
      job[i]->token += job[i]->cps;
      if (job[i]->token > job[i]->burst)
        job[i]->token = job[i]->burst;
    }
  }
}

void module_unload() {
  signal(SIGALRM, alarm_handler_save);
  alarm(0);

  for (int i = 0; i < MYTBF_MAX; i++) {
    free(job[i]);
  }
}

void module_load() {
  alarm_handler_save = signal(SIGALRM, alarm_handler);
  alarm(1);

  //模块卸载的地方，钩子函数，退出模块时调用
  atexit(module_unload);
}

mytbf_t *mytbf_init(int cps, int burst) {
  struct mytbf_st *self;

  if (!inited) {
    module_load();
    inited = 1;
  }

  int pos = get_free_pos();
  if (pos < 0)
    return NULL;

  self = malloc(sizeof(*self));
  if (self == NULL)
    return NULL;

  self->token = 0;
  self->cps = cps;
  self->burst = burst;
  self->pos = pos;

  job[pos] = self;

  return self;
}

int mytbf_fetchtoken(mytbf_t *ptr, int size) {
  struct mytbf_st *me = ptr;

  if (size <= 0)
    return -EINVAL;

  while (me->token <= 0) {
    pause();
  }

  int n = (me->token < size ? me->token : size);
  me->token -= n;

  return n;
}

int mytbf_returntoken(mytbf_t *ptr, int size) {

  if (size <= 0)
    return -EINVAL;

  struct mytbf_st *me = ptr;

  me->token += size;
  if (me->token > me->burst)
    me->token = me->burst;

  //即使用户换的个数超过最大值，有一些被丢弃
  //我们也告诉用户偿还成功
  return size;
}

int mytbf_destroy(mytbf_t *ptr) {
  struct mytbf_st *self = ptr;
  job[self->pos] = NULL;
  free(ptr);
  return 0;
}

```

使用该库的主体程序   

```
#include <errno.h>
#include <fcntl.h>
#include <signal.h>
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <string.h>

#include "mytbf.h"

#define BUFSIZE 1024
#define CPS 10
#define BURST 100

int main(int argc, char **argv) {
  int sfd, dfd = STDOUT_FILENO;
  char buf[BUFSIZE];
  int len, ret, pos;
  struct mytbf_t *tbf;

  if (argc < 2) {
    fprintf(stderr, "Usage: %s <filename> \n", argv[0]);
    exit(1);
  }

    tbf = mytbf_init(BUFSIZE, BURST);
    if(tbf < 0){
        fprintf(stderr, "mytbf() error"); 
        exit(1);
    }

  do {
    sfd = open(argv[1], O_RDONLY);
    if (sfd < 0) {
      if (errno != EINTR) {
        perror("open()");
        exit(1);
      }
    }
  } while (sfd < 0);

  while (1) {

    int sz = mytbf_fetchtoken(tbf, BUFSIZE);
    if(sz < 0){
        fprintf(stderr, "mytbf_fetch(): %s\n", strerror(-sz));
        exit(1);
    }

    while ((len = read(sfd, buf, sz)) < 0) {
      if (errno == EINTR)
        continue;
      perror("read()");
      break;
    }

    if (len == 0)
      break;

    //正常情况下token会自动消耗，完成计数的递减
    //但是一旦我们发现某些情况下读取到的字符少于
    //当前token时【比如文件末尾不足sz个字符时】
    //视频中要求是一次循环把每次申请到的token都消耗完
    //所以做了这样的处理
    if(sz - len > 0)
        mytbf_returntoken(tbf, sz-len);

    pos = 0;
    while (len > 0) {
      ret = write(dfd, buf + pos, len);
      if (ret < 0) {
        if (errno == EINTR)
          continue;
        perror("write()");
        exit(1);
      }
      pos += ret;
      len -= ret;
    }
  }

  close(sfd);
  mytbf_destroy(tbf);

  exit(0);
}
```









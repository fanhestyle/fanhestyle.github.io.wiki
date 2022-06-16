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

static int token = 0;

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
    token--;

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











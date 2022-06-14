# 1. 简介 

本课给出一个实际的示例，尝试使用多进程的方式解决，示例如下： 请找出区间[30000000,30000200]的质数    

# 2. 单进程的解法 

```
#define LEFT 30000000
#define RIGHT 30000200

int main() {
  int i, j;

  for (i = LEFT; i <= RIGHT; i++) {
    int mark = 1;
    for (j = 2; j < i / 2; j++) {
      if (i % j == 0) {
        mark = 0;
        break;
      }
    }
    if (mark)
      printf("%d is a primer!\n", i);
  }
}
```

# 3. 多进程之交叉分配法  

我们尝试使用3个进程来进行求解，从30000000开始分配给0号进程，3000000001分配给1号进程，300000002分配给2号进程，如此继续直到求解完毕， 主进程用来fork出额外的三个进程，并且主进程负责进行分配工作，代码如下：  

```
#include <stdio.h>
#include <stdlib.h>
#include <sys/types.h>
#include <sys/wait.h>
#include <unistd.h>

#define LEFT 30000000
#define RIGHT 30000200
#define N 3

int main() {
  int i, j, k;

  for (int i = 0; i < N; i++) {
    int pid = fork();
    if (pid < 0)
      continue;
    if (pid == 0) {
      int cnt = 0;
      for (j = LEFT + i; j <= RIGHT; j += N) {
        int mark = 1;
        for (k = 2; k < j / 2; k++) {
          if (j % k == 0) {
            mark = 0;
            break;
          }
        }
        if (mark)
          printf("%d is a primer!\n", j);
      }
      exit(0);
    }
  }

  for (i = 0; i < N; i++)
    wait(NULL);

  exit(0);
}
```

# 4. 池类算法  













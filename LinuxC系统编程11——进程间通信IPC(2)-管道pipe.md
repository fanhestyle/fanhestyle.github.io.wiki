# 1. 简介

管道是一种进程间通信的机制，在实际开发中也使用的非常多，它包括两类：

- 匿名管道  

- 命名管道  

匿名管道主要用于有亲缘关系的进程（主要是父子进程之间的通信）， 命名管道则可以用于任意管道之间的通信   

# 2. 匿名管道示例   

```
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <wait.h>

#define BUFSIZE 1024

int main() {
  int pd[2];
  char buf[BUFSIZE];
  int len;

  if (pipe(pd) < 0) {
    perror("pipe()");
    exit(1);
  }

  pid_t pid = fork();
  if (pid < 0) {
    perror("fork()");
    exit(1);
  }

  if (pid == 0) {
    close(pd[1]);
    len = read(pd[0], buf, BUFSIZE);
    write(STDOUT_FILENO, buf, len);
    close(pd[0]);
    exit(0);
  }
  close(pd[0]);
  write(pd[1], "Hello!\n", 7);
  close(pd[1]);
  wait(NULL);
  exit(0);
}
```


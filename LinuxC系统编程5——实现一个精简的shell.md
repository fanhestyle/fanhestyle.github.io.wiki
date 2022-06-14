# 1. 简介 

本课使用之前学习到的一些进程控制函数，实现一个精简版的shell，这个shell仅用来处理外部命令    

分析： shell运行命令的原理如下：    

1. shell上用户键入命令   
2. shell作为父进程fork子进程（这个子进程就是用户输入的命令），新fork出来的子进程执行exec调用， 并且shell开始wait子进程  
3. 命令的子进程结束，shell打印出命令行提示符($>hzx@vm)，等待新的用户命令，周而复始  

`tips: shell是一个无限循环，一直等待处理用户的输入`   

# 2. 实现细节   

- 处理内部命令   
 
我们需要解析用户的输入，并且解析每一个命令行的参数含义，比如用户输入 `ls -l /etc -hw -u a` 等命令的时候，我们需要对命令行的参数有详尽的解析，包括哪些是命令行的参数，哪些是参数的取值（并且用户合并某些参数的时候，我们亦需要支持），一般会采用下面的函数来处理命令行的参数   

```
       #include <unistd.h>

       int getopt(int argc, char * const argv[],
                  const char *optstring);

       extern char *optarg;
       extern int optind, opterr, optopt;

       #include <getopt.h>

       int getopt_long(int argc, char * const argv[],
                  const char *optstring,
                  const struct option *longopts, int *longindex);

       int getopt_long_only(int argc, char * const argv[],
                  const char *optstring,
                  const struct option *longopts, int *longindex);
```

- 处理外部命令   

处理外部命令相对简单一些，因为外部命令我们只需要读入一行内容，对这一行的内容分割，获取到每一个输入的单词，然后整体传递给exec   

需要使用的LinuxC API包括：   
- strsep   
- glob  


```
#include <glob.h>
#include <stdbool.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/types.h>
#include <sys/wait.h>
#include <unistd.h>

#define DELIMS "\n\t"

void printPrompt() { printf("$mysh-0.1 "); }

struct CmdInfo {
  glob_t gl;
};

void processInput(char *line, struct CmdInfo *cmd) {
  char *tok;
  int i = 0;

  while (1) {
    tok = strsep(&line, DELIMS);
    if (tok == NULL)
      break;
    if (tok[0] == '\0')
      continue;
    glob(tok, GLOB_NOCHECK | GLOB_APPEND * i, NULL, &cmd->gl);
    i = 1;
  }
}

bool isBuiltinCommand(char *cmd) {
  //目前支持的一些内部命令
  if (strcmp(cmd, "cd") == 0 || strcmp(cmd, "exit") == 0) {
    return true;
  }

  return false;
}

int main() {

  while (true) {

    char *buf = NULL;
    size_t buf_size = 0;

    struct CmdInfo cmd;

    printPrompt();
    if (getline(&buf, &buf_size, stdin) < 0) {
      perror("getline()");
      exit(1);
    }

    processInput(buf, &cmd);

    pid_t pid = fork();
    if (pid < 0) {
      perror("fork()");
      exit(1);
    }

    // child process
    if (pid == 0) {

      //如果是内部命令
      if (isBuiltinCommand(cmd.gl.gl_pathv[0])) {
        // TODO:
      } else {
        execvp(cmd.gl.gl_pathv[0], cmd.gl.gl_pathv);
        perror("execvp()");
        exit(1);
      }
    }

    wait(NULL);
  }
}

```













  

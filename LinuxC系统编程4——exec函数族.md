# 1. 概述 

本文主要介绍进程的替换执行函数 `exec` 系列函数族   

```
#include <unistd.h>

extern char **environ;

int execl(const char *pathname, const char *arg, .../* (char  *) NULL */);
int execv(const char *pathname, char *const argv[]);

int execlp(const char *file, const char *arg, .../* (char  *) NULL */);
int execvp(const char *file, char *const argv[]);

int execle(const char *pathname, const char *arg, .../*, (char *) NULL, char *const envp[] */);
int execve(const char *pathname, char *const argv[],char *const envp[]);

int execvpe(const char *file, char *const argv[], char *const envp[]);
```

exec函数族中包含有7个函数，其中的 execve 是系统调用，其他的6个函数都是使用它来实现的   

# 2. 函数族的分类   

## 2.1 按照l分类 【注意l和v是互斥的】

l是list的缩写，按照l进行分类的exec函数包括 execl   execlp  execle ， l参数是 const char *arg的可变形参，并且最后结尾必须使用NULL结尾，必须把NULL强制转换为 （char*)，也就是 (char*)NULL   

## 2.2 按照v分类 【v是vector，v和l是互斥的】

v是vector的缩写，按照v分类的exec函数包括 execv， execvp, execve, execvpe【特殊唯一一个包含7个字符的exec函数】  

## 2.3 按照e分类 【e是environment的缩写】

如果exec函数族中包含字母e，那么新的进程的环境遍历来自于exece系列函数中的envp参数，否则没有e的版本，它们的参数来自于当前进程的环境变量  

## 2.4 按照p分类 【p是path的缩写】

如果带有p的函数，那么搜索的时候会搜索PATH环境变量中的目录，否则不会搜索  

Tips：  

```
exec 很容易执行失败，其中最常见的原因有：

   ①  找不到文件或路径，此时 errno 被设置为 ENOENT。

   ②  数组argv 和envp  忘记用NULL结束，此时，errno被设置为 EFAUL。

   ③  没有对应可执行文件的运行权限，此时 errno 被设置为EACCES。
```

# 3. 示例程序   

```
#include <unistd.h>
#include <stdio.h>
#include <stdlib.h>
#include <strings.h>

int main()
{
    puts("Begin");
    //fflush(NULL); 不写这一行的话，重定向到文件这一行不会出现（原因是进程image完全被date程序替换了）
    //缓冲区在文件是变成了全缓冲
    
    //传参从 argv[0]开始
    execlp("date", "date", "+%s", (char*)NULL);
    
    //如果运行到这一行说明exec必定出错了
    perror("exec()");
    exit(1);

    puts("End");
    exit(0);
}
```
小tips:  
```
在exec中传入的argv[0]的参数是最终在 ps 命令中显示的进程标识名称，有些木马程序利用这一点隐藏它自己的名字 
```


# 4. 小结：整合fork-exec-wait

以上就是Linux中的所有进程控制的原语（fork-exec-wait）   

```
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>

int main() {
  puts("Begin");
  fflush(NULL);

  pid_t pid = fork();

  if (pid < 0) {
    perror("fork()");
    exit(1);
  }

  if (pid == 0) {

    execlp("date", "date", "+%s", (char *)NULL);
    perror("exec()");
    exit(1);
  }

  wait(NULL);
  puts("End");
  exit(0);
}
```




























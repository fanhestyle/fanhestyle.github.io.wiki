# 1. 简介

在进程领域我们设计到可重入的内容，在线程领域设计到的是线程安全的问题（Thread Safe），也就是两个概念  

- Reentrant   

- Thread Safe  

# 2. 线程安全和多线程IO

在标准库中提供的IO都是线程安全的，比如下面的代码：

```
void* thr_fun(void*){
  puts("aaa");
  puts("bbb");
  puts("ccc");
}
```
假设是由多个线程执行这个函数，那么我们看到的输出只会是”aaa", "bbb", "ccc" 这样的输出，不会出现 "aba" "cca"等这样交叠的输出，原因在于标准库的函数内部实现了互斥的机制。如果我们需要使用非互斥的版本，可以参考使用同名函数中带unlocked的版本   

```
       #include <stdio.h>

       int getc_unlocked(FILE *stream);
       int getchar_unlocked(void);
       int putc_unlocked(int c, FILE *stream);
       int putchar_unlocked(int c);

       void clearerr_unlocked(FILE *stream);
       int feof_unlocked(FILE *stream);
       int ferror_unlocked(FILE *stream);
       int fileno_unlocked(FILE *stream);
       int fflush_unlocked(FILE *stream);
       int fgetc_unlocked(FILE *stream);
``` 

假设我们写的程序是一个单进程单线程的版本，那么很显然我们完全没有必要调用内部加锁的版本，有时候极端情况下为了效率可以尝试使用这些函数，这样减少了内部无谓的加锁和解锁操作    










